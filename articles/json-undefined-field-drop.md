[⬅ Back to articles](../README.md)


# The field that vanished from the payload: `JSON.stringify` and `undefined`

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | Keys with `undefined` are absent from the wire (not `null`); logs disagree with the payload; "cleared" fields revert after reload |
| **Environment** | Any `JSON.stringify` pipeline with optional/conditionally-set fields |
| **Root cause** | `stringify` omits `undefined` object values (but nulls array items) — missing key vs `null` vs `undefined` are three different wire states |
| **Fix in one line** | Normalize at the transport boundary (filter `undefined` or map to `null` per the contract) + a test for the empty case |

> **TL;DR:** `JSON.stringify` silently drops keys whose value is `undefined` (while array elements become `null` — the asymmetry is in the spec). The log shows the key, the wire doesn't carry it, and a server reading PATCH semantics treats the missing key as "no change" — so a "cleared" field reverts after reload. Cure: normalize at the transport boundary — filter `undefined` or map it to `null` per the API contract — in one place, with a test asserting the wire shape for the empty case.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: a Vite + React settings form. An optional field ("middle name") was `undefined` when the user didn't fill it. The PATCH body sent it as `{"middleName": undefined}` in the console log — but the wire payload **lacked the key entirely**. The server's "clear this field" contract used explicit `null`… and the field silently kept its old value after an "update". The UI showed the new empty value; the DB disagreed.

</details>

## 🐛 Symptom

Keys whose value is `undefined` are absent from the serialized JSON — not `null`, absent. Logs (which print objects with the key visible) disagree with the payload (which has no key). After an update request, fields the UI cleared revert on reload.

## ⚙️ When it appears

```ts
const payload = { firstName: "Anna", middleName: undefined };
JSON.stringify(payload);      // '{"firstName":"Anna"}' — no middleName at all
console.log(payload);         // { firstName: "Anna", middleName: undefined }
```

Any optional field built conditionally (`obj.x = maybeUndefined`), spreads of partially-defined objects, or `?` chains that yield `undefined`.

The map of the vanishing key:

```text
UI state: { firstName: "Anna", middleName: undefined }
    │
    ▼
console.log(payload)          → middleName visible    ← the log lies
    │
    ▼
JSON.stringify(payload)
    │
    ├── object value undefined → KEY DROPPED
    └── array value undefined  → becomes null       ← the asymmetry
    │
    ▼
wire: {"firstName":"Anna"}
    │
    ▼
server PATCH semantics: missing key = no change
    │
    ▼
cleared field keeps its old value after reload   ← the revert
```

## 💡 The mechanics of the bug

`JSON.stringify` **omits** `undefined`: as an object property value (dropped), as an array element (becomes `null` — inconsistent with objects!), and it is the reason `JSON.stringify({ a: () => {} })` returns `'{}'`. > [!NOTE]
> The asymmetry between objects and arrays is the spec, not a bug — but it means "the field is missing" and "the field is undefined" and "the field is null" are three different wire states.

> [!IMPORTANT]
> Servers interpret a missing key as "no change" (PATCH semantics) — so an intended "clear the field" became "keep the old value".

## 🔬 How we found it

Compare the parsed wire body with the in-memory object:

```js
const body = JSON.stringify(payload);
JSON.parse(body).hasOwnProperty("middleName"); // false — key is gone
"middleName" in payload;                        // true — key is there (with undefined)
```

The difference between those two lines is the whole bug.

## 🩹 The fix

Normalize before serializing — decide explicitly between "omit", "null" and "default":

```ts
const clean = <T extends object>(o: T) =>
  Object.fromEntries(Object.entries(o).filter(([, v]) => v !== undefined));

// or map undefined → null when the API contract says "null clears the field":
const normalize = <T extends object>(o: T) =>
  Object.fromEntries(Object.entries(o).map(([k, v]) => [k, v === undefined ? null : v]));
```

TypeScript helps here: `exactOptionalPropertyTypes` distinguishes `field: string | undefined` (key present, maybe undefined) from `field?: string` (key optional), and `JSON.stringify` types won't save you — the normalization belongs at the transport boundary, in one place, with a test asserting the wire shape for the empty case.

---

## ✅ Takeaways (checklist)

1.  `JSON.stringify` drops `undefined` object values (but keeps them as `null` in arrays) — the log lies about the wire.
2.  Missing key vs `null` vs `undefined` are three different states on the wire; the API contract must say which one means "clear".
3.  Normalize at the transport boundary — one function, one test for the "empty optional" case.
4.  `console.log(payload)` before `fetch` is not evidence; inspect the request body itself.
5.  A UI "cleared" field that reverts after reload is the user-visible symptom of this class.


[⬅ Back to articles](../README.md)
