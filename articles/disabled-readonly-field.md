[⬅ Back to articles](../README.md)


# The field that disappeared from the form: `disabled` vs `readonly`

> A real-world case: a Next.js billing form. A "computed total" field was rendered as `<input value={total} disabled />` — and the server received a request without `total` at all. Validation on the backend demanded it: "total is required". The field was right there on the screen. Disabled inputs are not submitted — that's the spec, and nobody reread it.

## Symptom

A field visible on the screen is missing from the submitted form data (classic form `POST` or a `FormData`-based submission). JavaScript handlers reading `FormData` or `new URLSearchParams(new FormData(form))` don't see it either. With `readonly`, the same field is submitted — the two attributes differ in exactly this.

## When it appears

```html
<input name="total" value="42.00" disabled />   <!-- not submitted -->
<input name="total" value="42.00" readonly />   <!-- submitted, not editable -->
```

Any input that should *display* a value the server still needs: computed totals, derived IDs, "locked after approval" fields. The mistake is using `disabled` because it looks right (grayed out) without checking the semantics.

## The mechanics of the bug

The HTML spec: **disabled** controls are "successful" controls only in the sense that they are excluded from submission entirely — they contribute no entry to the form data set, cannot receive focus, and are skipped by tab order. **Readonly** controls are submitted but not user-editable. The attributes also affect styling, autocomplete and accessibility differently: a disabled input is removed from the accessibility tree's interactive parts (screen readers may skip it), while readonly is announced as read-only but present.

The trap is amplified by framework handlers: `Object.fromEntries(new FormData(form))` silently omits disabled fields, so the omission survives every refactor until the backend complains.

## How we found it

```js
const data = Object.fromEntries(new FormData(form));
console.log(data.total);   // undefined for disabled, "42.00" for readonly
```

One line toggling the attribute decides the whole question — and the Network tab shows the missing key in the payload.

## The fix

Choose by intent:

- **Value must reach the server** → `readonly` (with styling to communicate "not editable");
- **Field is genuinely off/irrelevant** (feature flag off, whole section disabled) → `disabled` — and don't expect its value;
- If the design demands the disabled look but the value must be sent, keep `readonly` and style it (`input[readonly] { color: … }`), or send the value from state instead of relying on form serialization.

Frameworks blur the line: many serialize state directly (`fetch` with a JSON body built from state), in which case `disabled` is harmless — but the moment a code path touches `FormData`, the attribute becomes load-bearing.

---

## Takeaways (checklist)

1.  `disabled` inputs are excluded from submission; `readonly` inputs are submitted but not editable — pick by whether the value must reach the server.
2.  `FormData`-based handlers inherit the omission silently — `Object.fromEntries(new FormData(form))` just won't have the key.
3.  Disabled fields also drop out of focus order and the interactive accessibility tree — a different problem than "not editable".
4.  The "disabled look" is achievable on a `readonly` input with CSS — semantics and styling are independent.
5.  The backend saying "total is required" for a field on the screen is the signature of this class.


[⬅ Back to articles](../README.md)
