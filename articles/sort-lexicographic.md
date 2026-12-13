[⬅ Back to articles](../README.md)


# 10 sorts before 2: the default sort is alphabetical

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | Numeric columns sort wrong (`10` before `2`, `100` before `20`); the "newest first" toggle shows the oldest item |
| **Environment** | Any JS table/list sorting values that are numbers stored as strings (CSV import, URL params, `input.value`) — or a comparator returning `NaN` |
| **Root cause** | `sort()` without a comparator compares UTF-16 code units; a comparator returning `NaN` is treated as `0`, so the array is arbitrarily permuted with no error |
| **Fix in one line** | Convert explicitly in the comparator (`Number(a) - Number(b)`); use `Intl.Collator({ numeric: true })` for codes; sort a copy of React state |

> **TL;DR:** `Array.prototype.sort()` without a comparator converts every element to a string and compares code units — `"10" < "2"`. A comparator that returns `NaN` (string minus string) is treated as `0`, so the array ends up arbitrarily permuted, silently. Cure: convert at the comparator boundary or store numbers as numbers; use `Intl.Collator({ numeric: true })` for "numbers inside strings"; never sort React state in place.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: an internal React admin table. Sorting by an "invoice number" column produced: `1, 10, 100, 11, 12, 2, 20, 3…`. Everyone had "seen it before" — and it still shipped, because the column looked alphabetical on purpose and the bug only mattered once numbers exceeded 9.

</details>

## 🐛 Symptom

Numeric columns sort wrong: `10` before `2`, `100` before `20`, dates as strings land `1.10.2025` before `1.2.2025`. No error; the data is simply in the wrong order, and the "newest first" toggle shows the oldest item on top.

## ⚙️ When it appears

```ts
rows.sort((a, b) => a.invoice - b.invoice); // ✗ NaN — a.invoice is a string
rows.sort();                                 // ✗ lexicographic
rows.sort((a, b) => String(a.invoice).localeCompare(String(b.invoice))); // ✗
```

Numbers stored as strings (CSV import, URL params, `input.value`) plus a comparator that doesn't know it — or no comparator at all.

The map of the wrong order:

```text
rows: [2, 10, 100, 20, 3]  (numbers stored as strings)
    │
    ▼
rows.sort()                       ← no comparator
    │
    ▼
every element → String()          ← "2", "10", "100", "20", "3"
    │
    ▼
compare UTF-16 code units:        "1" < "2"  →  "10" < "2"
    │
    ▼
result: [1, 10, 100, 2, 20, 3]    ← alphabetical, not numeric
    │
    ▼
UI shows "newest first" = oldest item on top   ← nobody notices for weeks
```

## 💡 The mechanics of the bug

`Array.prototype.sort()` without a comparator converts every element to a string and compares UTF-16 code units: `"10" < "2"` because `"1"` is before `"2"`. With a comparator, `localeCompare` applies language rules that also have no notion of magnitude — `"10"` still sorts before `"2"`.

> [!IMPORTANT]
> The comparison contract requires the callback to return negative/zero/positive for a/b. Returning `a.invoice - b.invoice` on strings yields `NaN` for every pair; per spec, `NaN` is treated as `0`, so the sort becomes a no-op with an arbitrary (implementation-defined) permutation — which is why it sometimes *looks* right on small arrays.

## 🔬 How we found it

```js
["2", "10", "1"].sort();                      // ["1", "10", "2"]
["2", "10", "1"].sort((a, b) => a - b);       // unchanged: NaN → 0
["2", "10", "1"].sort((a, b) => Number(a) - Number(b)); // ["1", "2", "10"]
```

> [!TIP]
> The second line is the trap: no error, no warning, same array in, "sorted" array out. Always test a comparator with `["2", "10", "1"]` — three values that expose both the string-sort and the NaN failure modes.

## 🩹 The fix

Convert explicitly in the comparator, and handle the empty case:

```ts
const byNumber = (key: string) => (a: T, b: T) => {
  const x = Number(a[key]), y = Number(b[key]);
  return (Number.isNaN(x) ? Infinity : x) - (Number.isNaN(y) ? Infinity : y);
};
rows.sort(byNumber("invoice"));
```

For mixed natural content (codes like `A-2`, `A-10`), `Intl.Collator` with `{ numeric: true }` compares embedded digits numerically:

```ts
const coll = new Intl.Collator(undefined, { numeric: true });
rows.sort((a, b) => coll.compare(a.code, b.code));
```

And remember `sort()` mutates: on React state, sort a copy (`[...rows].sort(...)`) or the re-render diff will fight you.

---

## ✅ Takeaways (checklist)

1.  `sort()` with no comparator is string sort — always. Passing numbers through it is a bug by construction.
2.  A comparator returning `NaN` is silently treated as `0`: the array ends up arbitrarily permuted, not crashed.
3.  Convert at the comparator boundary (`Number(...)`) or store numbers as numbers; never compare numeric strings directly.
4.  `Intl.Collator({ numeric: true })` handles "numbers inside strings" (codes, versions) properly.
5.  `sort()` mutates in place — sort a copy before setting state.
6.  A table test with values `2, 10, 100` catches the whole class in one line.


[⬅ Back to articles](../README.md)
