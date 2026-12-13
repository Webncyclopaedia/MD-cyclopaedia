[⬅ Back to articles](../README.md)


# The filter that never filtered: the string `"false"` is truthy

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | Boolean settings from strings are always-on or inverted: `"false"`, `"0"`, `" "` are all truthy; only removing the param turns the feature off |
| **Environment** | Any boolean check over query params, `data-` attributes, localStorage, or string JSON fields |
| **Root cause** | Only `false, 0, "", null, undefined, NaN` are falsy — `"false"` is a four-character non-empty string, as truthy as `"yes"` |
| **Fix in one line** | An explicit conversion helper (trimmed lowercase `=== "true"`, or an accepted set); distinguish absent vs present-false with `params.has()` |

> **TL;DR:** Every query param, attribute and storage read yields a string — and `"false"`, `"0"`, `" "` are all truthy, since only `false, 0, "", null, undefined, NaN` are falsy. The check works when the param is absent (`null` is falsy), so the happy path looks right and only the "explicitly off" state misbehaves. Cure: one explicit conversion helper (`v?.trim().toLowerCase() === "true"` or an accepted set), applied at the URL→state boundary, with `params.has()` where "absent" and "off" differ.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: a React catalog reading URL params: `const featured = new URLSearchParams(location.search).get("featured")`. Toggling the filter appends `?featured=false` — and the filter switches on when the user switches it off.

</details>

## 🐛 Symptom

Boolean settings from strings behave inverted or always-on: a query param, a `data-` attribute, a localStorage value or a JSON field that holds `"false"` turns the feature on. Disabling the filter does nothing; the only way to turn it off is to remove the parameter entirely.

## ⚙️ When it appears

```ts
const featured = params.get("featured");   // "false" — a non-empty string
if (featured) { applyFilter(); }           // always true
```

Also: `Boolean(localStorage.getItem("darkMode"))` — `"false"` is `true`. And `!!props.value` where value came from an attribute — attributes are strings.

The map of the inverted toggle:

```text
URL: ?featured=false
    │
    ▼
params.get("featured") → "false"      (a four-character string)
    │
    ▼
if (featured) → truthy → applyFilter()
    │
    ▼
user turned the filter OFF → it is ON     ← inverted, no error anywhere
    │
    ▼
only removing the param (null → falsy) turns it off
```

## 💡 The mechanics of the bug

JavaScript has exactly six falsy values: `false, 0, "", null, undefined, NaN`. The string `"false"` is not one of them — it's a four-character non-empty string, as truthy as `"yes"`. There's no implicit conversion from string to boolean by content; string→boolean is "is it non-empty", full stop.

> [!IMPORTANT]
> The failure mode is pernicious because the check *works* when the param is absent (`null` is falsy) — so the happy path looks right, and only the "explicitly off" state misbehaves.

## 🔬 How we found it

```js
Boolean("false");   // true
Boolean("0");       // true
params.get("off") ? "on" : "off"; // "on" — for the string "false"
```

> [!TIP]
> Audit grep for the class: `if (` followed by `.get(`, `localStorage.getItem`, `dataset.` — every one of those returns a string.

## 🩹 The fix

Convert explicitly, and decide what counts as true:

```ts
// strict: only the literal "true" (case-insensitive) enables
const truthy = (v: string | null) => v?.trim().toLowerCase() === "true";

const featured = truthy(params.get("featured"));
```

Or map the accepted set explicitly (`"1", "yes", "true"`), and for tri-state semantics (absent ≠ off) check `params.has()` separately. The same helper belongs in the URL→state layer of every router integration, applied in one place.

---

## ✅ Takeaways (checklist)

1.  `"false"`, `"0"`, `" "` are all truthy — only `false, 0, "", null, undefined, NaN` are falsy.
2.  Every query param, attribute and storage read yields a string; a boolean check on it is a bug waiting for the "explicitly off" state.
3.  Convert with a single explicit helper (`=== "true"` after trim/lowercase, or an accepted-set), not with `Boolean()`.
4.  Distinguish "absent" from "present and false" when the semantics differ (`params.has()`).
5.  Grep for `if (…get(`/`getItem(`/`dataset.` in conditionals — that's the whole audit for this class.


[⬅ Back to articles](../README.md)
