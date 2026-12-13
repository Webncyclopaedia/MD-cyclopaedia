[⬅ Back to articles](../README.md)


# The row that kept someone else's state: React keys from array index

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | Row-local state (uncontrolled inputs, focus, toggles, animations) migrates to the wrong item after delete, insert or sort |
| **Environment** | React lists keyed by array index (`key={index}`) whose rows hold internal state |
| **Root cause** | Key is identity across renders — index keys are slot identity, so React reuses the same component instance for a different item while the uncontrolled state stays with the slot |
| **Fix in one line** | Key by stable item identity minted at data-creation time (`crypto.randomUUID()` stored with the item), never during render |

> **TL;DR:** React reconciles children by key, and the key is the item's identity across renders. With `key={index}`, identity is the *slot*, not the *item*: when items shift, React reuses the same component instance — the same DOM node, input value, focus — and mounts the next item's props into it. The bug lives in uncontrolled state; controlled data always looks fine. Cure: `key={task.id}` with an id minted at creation (`crypto.randomUUID()` stored with the item), never generated during render.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: a Vite + React task board. Rows rendered with `key={index}`. Delete row 2 — and row 3's input fields inherit row 2's half-typed values; row 4's checkbox flips. The data is right, the inputs lie. It also reproduces with sorting: type into a row, sort the list, and the text follows the position, not the task.

</details>

## 🐛 Symptom

Component-local state (uncontrolled inputs, focus, expanded/collapsed, animations) ends up attached to the wrong item after delete, insert or sort. React warns about duplicate keys in some variants. Controlled data looks fine; only the imperatively-held state migrates between rows.

## ⚙️ When it appears

```tsx
{tasks.map((task, index) => (
  <TaskRow key={index} task={task} />   // ← identity = position, not item
))}
```

Any list where items can move (delete, insert, sort, filter) while rows hold internal state.

The map of the migrating state:

```text
rows keyed by index: [A, B, C] → keys 0, 1, 2
    │
    ▼
user types "A" into row 2's input (slot key=1)
    │
    ▼
row 1 (item A) is deleted → the array shifts
    │
    ▼
React: "slot key=1 still exists" → REUSES the same DOM node
    │
    ▼
item C's props are mounted into the old instance
    │
    ▼
the typed "A" now appears in row 1 (slot 1)   ← state belongs to the slot
```

## 💡 The mechanics of the bug

> [!IMPORTANT]
> React reconciles children by key: the key is the item's identity across renders. With `key={index}`, identity is the *slot*, not the *item*. When items shift, React sees "slot 2 still exists" and **reuses the component instance** — the same DOM node, the same uncontrolled input value, the same focus — but mounts the next item's props into it. Internal state belongs to the slot and stays put while the data moves.

The nastier variant: a component that fetches in an effect keyed by `task.id` shows a flash of the previous item's data, because the effect re-runs *after* the instance is reused — stale state paints first.

## 🔬 How we found it

> [!TIP]
> The three-row test exposes it in ten seconds: type "A" into row 2's input, delete row 1 — the "A" migrates with the slot, not with the item. In DevTools → Components, inspect the key prop: it changes when items move, which is the definition of a non-identity key.

## 🩹 The fix

Key by stable item identity:

```tsx
{tasks.map((task) => (
  <TaskRow key={task.id} task={task} />   // ← identity = the item
))}
```

If items genuinely lack an id, mint one at creation (`crypto.randomUUID()` stored with the item) — not at render. And audit `key` usage beyond lists: the same slot-vs-item confusion breaks `useEffect` dependency assumptions inside row components.

---

## ✅ Takeaways (checklist)

1.  `key` is identity, not decoration: index keys make React reuse the wrong component instance when items move.
2.  The bug lives in *uncontrolled* state: inputs, focus, toggles, animations — controlled data always looks fine.
3.  Mint stable ids at data-creation time; never generate keys during render.
4.  The three-row test (type, delete, observe migration) exposes it in ten seconds.
5.  Effects inside row components (fetch per id) make the stale-data flash visible even without inputs.


[⬅ Back to articles](../README.md)
