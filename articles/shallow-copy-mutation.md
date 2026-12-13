[⬅ Back to articles](../README.md)


# The state that changed by reference: nested objects and immutability

> A real-world case: a Vite + React kanban. A "move task" action did `board.columns[from].tasks.push(task)` before `setBoard(newBoard)` — where `newBoard` was `board` copied with a spread. The task appeared, but dragging stopped working, a memoized column refused to re-render, and undo restored the wrong board. The state was "updated" — the objects inside it were the same ones.

## Symptom

React "misses" updates to nested objects: a component with `memo`/`PureComponent` doesn't re-render, `useEffect` with an object dependency doesn't fire, `Object.is(prev, next)` is `true` for objects that logically changed. The data is right if you inspect it; the UI is stale.

## When it appears

```ts
const newBoard = { ...board };                    // shallow copy
newBoard.columns[0].tasks.push(task);             // ← mutates the ORIGINAL object
setBoard(newBoard);                               // same reference inside → no-op for React
```

Shallow spreads of objects that contain nested objects/arrays. The spread copies references; mutation reaches through them into the previous state.

## The mechanics of the bug

React decides "did anything change?" with `Object.is` on the state and props references. A shallow copy creates a new outer object, but the nested objects are the *same references* — and mutating them changes the previous state too. Three consequences stack:

1.  **Memoization breaks silently**: `React.memo(Column)` compares `prev.tasks === next.tasks` → `true` → skip render.
2.  **Effect dependencies lie**: `[board]` deps compare equal → the effect that should refetch/sync doesn't run.
3.  **Time travel corrupts**: undo/redo snapshots and dev-tools time travel hold references to objects that were mutated in place — every snapshot shows the final state.

## How we found it

```js
const snapshot = { ...board };
newBoard.columns[0].tasks.push(task);
snapshot.columns[0].tasks.length === newBoard.columns[0].tasks.length;
// true — the "old" state changed too. Reference leak confirmed.
```

React DevTools "highlight updates" also shows which components re-rendered (or, here, didn't).

## The fix

Change identity at every level the update touches:

```ts
setBoard((b) => ({
  ...b,
  columns: b.columns.map((col, i) =>
    i === from
      ? { ...col, tasks: col.tasks.filter((t) => t.id !== task.id) }
      : i === to
        ? { ...col, tasks: [...col.tasks, task] }
        : col
  ),
}));
```

Or stop hand-rolling it: Immer's `produce` lets you write the mutation style and returns a structurally new state; libraries like zustand enforce immutable updates in the store. The rule is contractual: **if a reference reaches the UI, treat it as frozen** — mutate nothing you've ever handed to `setState`.

---

## Takeaways (checklist)

1.  A spread is one level deep: nested objects keep their old references, and mutating them changes the previous state.
2.  React compares references with `Object.is` — "logically changed" counts for nothing.
3.  The symptom is silence: memoized components skip renders, effects skip runs, no error anywhere.
4.  Snapshot/time-travel features (undo, dev-tools) are corrupted by in-place mutation — every snapshot shows the final state.
5.  Immer (`produce`) is the standard escape hatch if the update paths get deep; it enforces the contract for you.


[⬅ Back to articles](../README.md)
