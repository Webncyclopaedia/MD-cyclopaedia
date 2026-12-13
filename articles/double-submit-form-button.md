[⬅ Back to articles](../README.md)


# The order that was charged twice: a submit button inside a form

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | One click produces two identical requests, milliseconds apart; sometimes a reload loses the form |
| **Environment** | A `<button>` (default `type="submit"`) with an `onClick` that does network work, inside a `<form>` with its own submit handler |
| **Root cause** | Click handler and native form submission both run — two owners of the same intent |
| **Fix in one line** | One owner of submission; `type="button"` for non-submitting buttons; idempotency keys server-side |

> **TL;DR:** A `<button>` inside a `<form>` is `type="submit"` by default: its `click` handler *and* the native form submission (which fires `onSubmit`) both run — so two handlers doing network work send two requests per click. Cure: one owner of submission (the form's `onSubmit` with `preventDefault`, or a `type="button"` click handler — never both), `type="button"` declared explicitly on every non-submitting button, and an idempotency key at the payment boundary as the seatbelt.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: a Next.js checkout. The "Pay" button lives inside a `<form>`, and its `onClick` calls the payment API directly — without `preventDefault`. The user clicks once. The network tab shows **two** POSTs. Two charges, one click.

</details>

## 🐛 Symptom

Every user action produces two identical requests, milliseconds apart. Sometimes only one completes before the page navigates — so the bug looks like a random double charge, or "sometimes the page reloads and loses the form".

## ⚙️ When it appears

```tsx
<form onSubmit={submitOrder}>
  …
  <button onClick={() => pay()}>Pay</button>  {/* ← type="submit" by default */}
</form>
```

`<button>` inside a form defaults to `type="submit"`. The click handler runs *and* the browser submits the form, which runs `onSubmit` — the same payload goes out twice unless `preventDefault` is called somewhere.

The map of one click, two charges:

```text
user clicks "Pay"
    │
    ▼
button activation (type="submit" default)
    │
    ├─ click handler runs        → POST /pay   (charge #1)
    │
    └─ native form submission    → onSubmit    → POST /pay   (charge #2)
    │
    ▼
two identical requests, one click    ← the support ticket
```

## 💡 The mechanics of the bug

> [!IMPORTANT]
> The button's activation behaviour is part of the platform: a `type="submit"` button both fires `click` and triggers form submission (which fires `submit`). Handlers on both ends that both do network work will both run. React devs used to `onClick={...}` on `<div>`s forget the default; the bug usually appears when a plain button is pasted into an existing form, or a form wraps a previously standalone block.

Variants of the same family:

- `type="submit"` button plus a `click` listener that calls `fetch` and never prevents — double submit;
> [!TIP]
> Pressing Enter in a text input submits the form too — test keyboard submission, not only clicks.
- `form.submit()` called from `onSubmit` itself (bypassing validation and re-triggering logic).

## 🔬 How we found it

Open the Network tab, click once: two identical POSTs. Or log both ends:

```js
onClick={() => console.log("click")}
onSubmit={() => console.log("submit")}
// one click → "click" then "submit"
```

## 🩹 The fix

One intent, one handler. Decide who owns submission:

```tsx
// Option A: the form owns it
<form onSubmit={(e) => { e.preventDefault(); pay(); }}>
  <button type="submit">Pay</button>
</form>

// Option B: the click owns it — opt the button out of submission
<button type="button" onClick={pay}>Pay</button>
```

For every non-submitting button inside a form (edit, copy, preview), `type="button"` is not a style choice — it's the contract. And add the duplicate guard at the payment boundary (idempotency key per intent), because double submission also happens with double clicks and slow networks.

---

## ✅ Takeaways (checklist)

1.  A `<button>` inside a `<form>` is `type="submit"` by default — its `click` handler plus native submission both run.
2.  Non-submitting buttons in forms must declare `type="button"` explicitly.
3.  One owner of submission: either the form's `onSubmit` (with `preventDefault`) or a `type="button"` click handler — never both doing network work.
4.  Enter key in a text field submits the form too — test keyboard submission, not only clicks.
5.  Server-side idempotency keys are the seatbelt for the double-submission class, whatever the front end does.


[⬅ Back to articles](../README.md)
