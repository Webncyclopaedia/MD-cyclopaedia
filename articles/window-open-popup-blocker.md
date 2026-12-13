[⬅ Back to articles](../README.md)


# The window that never opened: popup blockers and async popups

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | `window.open` after an `await` silently returns `null` or rejects `NotAllowedError` — no popup, no user-visible warning; "works when the backend is fast" |
| **Environment** | Any popup opened outside the user-activation window (after an await, timer, or any async gap) |
| **Root cause** | Popup blockers allow `window.open` only in the direct call stack of a user gesture — transient activation dies across async boundaries |
| **Fix in one line** | Open synchronously in the click handler (`window.open("about:blank")`), navigate the popup after the async work; close it on failure |

> A real-world case: a Vite + React OAuth flow. The "Sign in with Provider" button fetches the auth URL from the backend, then calls `window.open(authUrl)` with the response. On desktop it works — sometimes. On other machines and in Safari it never opens: no window, no error the user can see, and the promise rejects with `NotAllowedError`. The code "worked in staging", where the backend answered in 20ms.

## 🐛 Symptom

`window.open` silently returns `null` (or the promise-based variant rejects): no popup, no warning the user understands, no console error unless you look. The same code works when the preceding step is fast — which makes it look flaky. Popup-blocked notifications, if any, appear in the address bar and are missed.

## ⚙️ When it appears

```ts
async function signIn() {
  const url = await api.getAuthUrl();   // ← the gesture dies here
  window.open(url);                     // ← NotAllowedError: too late
}
```

`window.open` called **outside the user-activation window**: after an `await`, a timer, or any async gap between the click and the call. Popup blockers allow `window.open` only in the direct call stack of a user gesture.

## 💡 The mechanics of the bug

Popups are the classic abuse vector, so browsers gate them on **user activation** — the same budget that gates the Clipboard API and fullscreen. The activation is consumed or expires across async boundaries: an `await` on a network round trip ends the "transient activation", and the subsequent `window.open` is treated as programmatic. Safari is the strictest; Chrome allows a short grace period; Firefox varies.

The reliable pattern is to invert the order: open the popup **first** (synchronously in the click handler), then fill it. The popup starts as a blank window you own; nothing can be blocked because the gesture is live.

## 🔬 How we found it

```js
button.addEventListener("click", async () => {
  const w = window.open("about:blank");   // ← log it right here
  const url = await api.getAuthUrl();
  console.log(w);                          // null after a slow fetch — activation gone
});
```

Open before awaiting, and `w` is a real window in every engine.

## 🩹 The fix

Open synchronously, navigate later:

```ts
function signIn() {
  const popup = window.open("about:blank", "oauth", "width=480,height=640");
  api.getAuthUrl()
    .then((url) => { popup!.location.href = url; })
    .catch(() => popup?.close());   // don't leave an empty popup on failure
}
```

Alternatives when the popup pattern is unacceptable: top-level redirect (`location.href = authUrl`) with a `redirect_uri` back into the app, or a hidden iframe flow — but both have their own third-party-cookie constraints (see the embed article in this series). The rule: anything that must escape the popup blocker happens in the same synchronous task as the click.

---

## ✅ Takeaways (checklist)

1.  `window.open` is allowed only within the user-activation window — an `await` before it usually voids the gesture.
2.  Blocked popups fail silently: `null` return, a rejected promise, maybe an address-bar hint — always check the return value.
3.  The robust pattern is open-then-fill: `window.open("about:blank")` in the handler, navigate the popup after the async work.
4.  Close the popup on failure — an empty orphan window is its own support ticket.
5.  Engines differ in grace periods; Safari is the canary. Test the slow-network path, not just staging.


[⬅ Back to articles](../README.md)
