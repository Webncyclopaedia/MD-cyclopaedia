[⬅ Back to articles](../README.md)


# The loop that didn't wait: `forEach` + `async`

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | "Import complete" fires before the first save finishes; rows save later, out of order, or after the user left |
| **Environment** | Any `forEach`/`map`/`filter` over items with an `async` callback containing `await` |
| **Root cause** | `forEach` discards the callback's return value — the `await` suspends the callback, not the loop, so the promises are started but never awaited |
| **Fix in one line** | Sequential when order/rate limits matter (`for…of` + `await`), concurrent with `Promise.all(rows.map(...))` when they don't |

> **TL;DR:** `forEach` (like `map`/`filter`) discards the callback's return value, so an `async` callback inside it is *started*, not awaited — the code after the loop runs immediately while the saves trickle in later. Cure: wait for each row sequentially (`for…of` + `await`) when order or rate limits matter, or run them concurrently and wait with `Promise.all` — `Promise.allSettled` when per-row failure must not kill the batch.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: a Vite + React importer. A function loops over uploaded rows and calls `await saveRow(row)` for each — inside `rows.forEach(async (row) => { await saveRow(row) })`. The "Import complete" toast fires before the first request finishes, half the rows save after the user navigates away, and the success counter shows a number that matches nothing.

</details>

## 🐛 Symptom

Code that reads like "for each row, await saving it" does not wait: the code after the loop runs immediately, and the awaited operations complete later, out of order, or after the component is gone. No error. Every `await` inside the callback is honored — the loop itself just doesn't care.

## ⚙️ When it appears

```ts
rows.forEach(async (row) => {
  await saveRow(row);        // honored, but nobody waits for it
});
toast.success("Import complete"); // ← fires immediately
```

`forEach`, `map`, `filter`, `reduce` accept a callback and **discard its return value**. An `async` callback returns a promise; `forEach` ignores it, so the loop is done the moment the callbacks are *started*.

The map of the unawaited loop:

```text
rows.forEach(async (row) => { await saveRow(row) })
    │
    ▼
callback starts → hits await → suspends THE CALLBACK ONLY
    │
    ▼
forEach discards the returned promise → the loop is "done"
    │
    ▼
toast.success fires immediately          ← before the first save settles
    │
    ▼
saves complete later, all at once        ← or after the user left
```

## 💡 The mechanics of the bug

> [!IMPORTANT]
> `await` suspends the *current* async function until its promise settles — it doesn't suspend the caller of the function containing it. Inside a `forEach` callback, `await` suspends that callback only; `forEach` has already moved on. The practical consequences:

1.  **No completion signal** — nothing aggregates the per-row promises, so "done" is declared before anything is done.
2.  **Concurrency by accident** — all saves start at once (a burst of requests), which can trip rate limits or violate row-order dependencies.
3.  **Untracked rejections** — a promise `forEach` discards is a promise whose rejection nobody handles.

## 🔬 How we found it

```ts
const t0 = Date.now();
rows.forEach(async () => { await saveRow(row); });
console.log(Date.now() - t0);        // ~0ms — the loop "finished" instantly
```

> [!TIP]
> The zero-milliseconds measurement is the whole diagnosis: an async loop that truly awaited would take at least the sum (or the max) of the awaited times.
## 🩹 The fix

Wait for each row (sequential — when order or rate limits matter):

```ts
for (const row of rows) {
  await saveRow(row);
}
```

Or run them concurrently *and* wait for all (when order doesn't matter):

```ts
await Promise.all(rows.map((row) => saveRow(row)));
toast.success("Import complete");
```

`Promise.all` fails fast — if partial success matters, `Promise.allSettled` gives per-row results without aborting the batch.

---

## ✅ Takeaways (checklist)

1.  `forEach`/`map` discard the callback's return value — an `async` callback inside them is started, not awaited.
2.  `await` suspends the containing async function, not the loop that called it.
3.  Sequential when order/rate limits matter (`for…of` + `await`), concurrent with `Promise.all` when they don't — decide deliberately.
4.  `Promise.allSettled` for batches where per-item failure must not kill the rest.
5.  The instant "loop finished" measurement is the fingerprint of the whole class.


[⬅ Back to articles](../README.md)
