[⬅ Back to articles](../README.md)


# The steps that reordered themselves: integer-like keys sort first in JS objects

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | Object entries with integer-like keys (`"1"`, `"2"`, `"10"`) always come first in ascending numeric order, regardless of the literal's order |
| **Environment** | Any object/`Record` keyed by numeric strings: steps, tabs, priorities, counters |
| **Root cause** | The spec fixes key order: integer-like keys first (ascending), then strings by insertion, then symbols — identical in every engine |
| **Fix in one line** | Use a `Map` (insertion order for all keys), non-numeric key prefixes, an explicit order array — or sort explicitly |

> **TL;DR:** Object key order is specified, and it's not insertion order for everything: integer-like keys (`"1"`, `"10"`) always come first in ascending numeric order, then string keys by insertion. Every engine does this by design. Cure: if order matters, use a `Map` (preserves insertion order for all key types), a non-numeric key prefix (`step1`), an explicit order array — or sort `Object.keys()` numerically at the boundary.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: a React wizard where step configuration is an object keyed by step number. The author listed keys in the intended order — and the UI showed them in a different one. Object key order, not the author's intent, decided.

</details>

## 🐛 Symptom

Object entries with integer-like keys ("1", "2", "10") always come first in ascending numeric order, regardless of insertion order. Everything else (non-numeric keys) follows in insertion order. Iteration order differs between the object literal and what the author "obviously" meant.

## ⚙️ When it appears

```ts
const steps = {
  intro:  "Intro",
  "1":    "Personal data",
  "2":    "Address",
  "10":   "Review",      // ← authored last, renders after "2"
  notes:  "Notes",
};
Object.keys(steps);
// ["1", "2", "10", "intro", "notes"]  ← integer-like keys first, numerically
```

Any object keyed by numeric strings — steps, tabs, priorities, counters, ids stored as "1", "2".

The map of the two-pass iteration:

```text
const steps = { intro, "1", "2", "10", notes }
    │
    ▼
Object.keys / iteration begins
    │
    ▼
pass 1: integer-like keys → ascending numeric
    │
    ▼
"1", "2", "10"                        ← hoisted, sorted numerically
    │
    ▼
pass 2: string keys → insertion order
    │
    ▼
"intro", "notes"
    │
    ▼
result: ["1", "2", "10", "intro", "notes"]   ← literal order ignored
```

## 💡 The mechanics of the bug

The spec (since ES2015) defines property order precisely, and it is not insertion order for everything:

1.  **Integer-like keys** (array indices: "0"…"2^32−2") first, **in ascending numeric order**;
2.  then **string keys** in insertion order;
3.  then **symbols** in insertion order.

> [!IMPORTANT]
> It's not a bug or an engine quirk — every engine does this, because integer keys must behave like array indices for the object-as-lookup-table fast path. So `"10"` sorts between `"2"` and `"intro"` no matter where the author wrote it.

## 🔬 How we found it

```js
const o = { b: 1, "2": 2, a: 3, "1": 4 };
Object.keys(o); // ["1", "2", "b", "a"] — numeric keys hoisted, numerically sorted
```

> [!TIP]
> The fingerprint is trivial: reorder the object literal — the iteration order doesn't move.

## 🩹 The fix

Don't encode order in object keys. Either prefix the keys so they're not integer-like, or keep an explicit order array:

```ts
const steps: Record<string, Step> = { step1: …, step2: …, step10: … }; // non-integer keys
const order = ["intro", "step1", "step2", "step10", "notes"];
order.map((k) => steps[k]);
```

Or use a `Map`, which preserves insertion order for all key types:

```ts
const steps = new Map<string, Step>([["1", …], ["2", …], ["10", …]]);
[...steps.keys()]; // ["1", "2", "10"] — as inserted
```

If the object comes from JSON and the keys must stay numeric, sort explicitly: `Object.keys(o).sort((a, b) => Number(a) - Number(b))`.

---

## ✅ Takeaways (checklist)

1.  Object key order is specified: integer-like keys first (ascending), then strings by insertion, then symbols. Never rely on literal order for numeric keys.
2.  This is not an engine quirk — it's the same in every browser, and it can't be opted out of.
3.  If order matters, use a `Map`, a non-numeric key prefix, or an explicit order array.
4.  A Record keyed by numeric strings is a latent ordering bug; the type system won't warn you.
5.  A test asserting `Object.keys()` order on a fixture with keys 1, 2, 10 catches it before the UI does.


[⬅ Back to articles](../README.md)
