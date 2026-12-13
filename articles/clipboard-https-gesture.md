[⬅ Back to articles](../README.md)


# The copy button that worked only over HTTPS: Clipboard API permissions

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | The "Copy" button does nothing: `navigator.clipboard` is `undefined` (http), or `writeText` rejects with `NotAllowedError` (gesture/permission) |
| **Environment** | Clipboard API gated twice: secure context (only `localhost` is exempt from HTTPS) and live user activation; Safari stricter still |
| **Root cause** | Clipboard write is a powerful capability — browsers gate it by secure context and require the call within the user gesture; an `await` before `writeText` can drop the activation |
| **Fix in one line** | Feature-detect `isSecureContext`; call `writeText` synchronously inside the click handler; keep `execCommand("copy")` as the fallback; show real failure feedback |

> **TL;DR:** Clipboard write is gated twice: the API exists only in secure contexts (`navigator.clipboard` is `undefined` over plain http) and the call must happen within the user's gesture — an `await` between click and copy can drop the activation on some engines, and Safari demands the gesture directly. Cure: feature-detect `window.isSecureContext`, call `writeText` synchronously inside the click handler (prep the text first), keep the `execCommand("copy")` legacy path as the fallback — and report failures instead of a silent button.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: a Vite + React tool deployed on an internal staging host over plain HTTP. The "Copy config" button worked in the office (behind an https-terminating proxy) and silently failed for a colleague hitting the server directly: `navigator.clipboard` is `undefined`, `writeText` rejects with `NotAllowedError`. In Safari it also demanded a real user gesture. Same code, three different failure modes.

</details>

## 🐛 Symptom

`navigator.clipboard` is `undefined` (insecure context), or `writeText()` rejects with `NotAllowedError` (no user gesture / permission denied). A try/catch shows the failure, but users just report "the button does nothing". On some browsers it works on the first click and fails on a retry triggered programmatically.

## ⚙️ When it appears

```ts
async function copyConfig() {
  await navigator.clipboard.writeText(config);  // ← throws / undefined on http
}
```

- **Non-secure origins** (`http://`, `localhost` is the only http exception): the whole Clipboard API is gated behind "secure context".
- **No user activation**: a copy triggered from `useEffect`, a timer, or a chained promise after an await is no longer "within the gesture".
- **Safari specifics**: `navigator.clipboard.writeText` requires the gesture directly; the older `document.execCommand("copy")` needs a selection and a `copy` event listener.

## 💡 The mechanics of the bug

> [!IMPORTANT]
> Clipboard write is a powerful capability, so browsers gate it twice: the API exists only in secure contexts, and the call must happen during user activation (roughly, within the same task as a real interaction). An `await` before `writeText` can drop the activation window in some engines — which is why "works on click, fails after an async prep step" is a reported shape.

`document.execCommand("copy")` is the legacy fallback: deprecated, but it works over http and accepts a `copy` event handler placing data on the clipboard. Between the three behaviors, a "simple copy button" has four different code paths in the wild.

The map of the three failure modes:

```text
user clicks "Copy config"
    │
    ▼
clipboard write requested
    │
    ├── secure context?
    │     └─ http:// (not localhost) → navigator.clipboard is undefined   ← failure 1
    │
    ├── user activation still live?
    │     └─ await / timer happened first → NotAllowedError               ← failure 2
    │
    └── Safari? → the gesture must be direct                              ← failure 3
    │
    ▼
the button "does nothing"            ← the report
```

## 🔬 How we found it

```js
navigator.clipboard;             // undefined on http
window.isSecureContext;          // false — the whole family of APIs is gated
navigator.clipboard.writeText("x").catch((e) => console.log(e.name));
// NotAllowedError on Safari without a direct gesture
```

## 🩹 The fix

Feature-detect, keep the call inside the gesture, degrade gracefully:

```ts
async function copyText(text: string) {
  if (navigator.clipboard && window.isSecureContext) {
    try {
      await navigator.clipboard.writeText(text);   // direct call: gesture is still live
      return true;
    } catch { /* fall through to the legacy path */ }
  }
  // legacy: execCommand needs a selection and a copy listener
  const ta = document.createElement("textarea");
  ta.value = text;
  ta.style.position = "fixed"; ta.style.opacity = "0";
  document.body.appendChild(ta);
  ta.select();
  const ok = document.execCommand("copy");
  ta.remove();
  return ok;
}
```

Rule: call `writeText` **synchronously within the click handler** — do the async prep first and hold the text ready. Show real feedback on failure ("Copy failed — select manually") instead of a silent button.

> [!TIP]
> `window.isSecureContext` is the one-line check for the whole gating family — it is `false` over plain http and `true` on `localhost`.

---

## ✅ Takeaways (checklist)

1.  The Clipboard API exists only in secure contexts — `navigator.clipboard` is `undefined` over http; `isSecureContext` is the check.
2.  `writeText` must run within the user gesture; an `await` between click and copy can lose the activation on some engines.
3.  Safari and legacy engines need the `execCommand("copy")` path with a selection — keep it as the fallback, not the primary.
4.  A silent failure is the worst UX: catch, report, and offer manual selection.
5.  Test on the actual deployment origin, not only on `localhost` — secure context is a property of the URL.


[⬅ Back to articles](../README.md)
