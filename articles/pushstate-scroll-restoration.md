[⬅ Back to articles](../README.md)


# The list that opened mid-page: SPA navigation and scroll restoration

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | Back lands at the top instead of the remembered position — or a new page inherits the previous page's scroll; sometimes both |
| **Environment** | SPAs with client routing: browser per-entry restoration, the router's `scrollTo`, and async content growth all fight over one scroll position |
| **Root cause** | Scroll ownership is split; "scrollTo(0,0) on every navigation" fires on Back too, and a restored scroll lands before content has height |
| **Fix in one line** | Branch on PUSH vs POP; `history.scrollRestoration = "manual"`; remember position per history key; restore after the content has height |

> **TL;DR:** Three systems fight for one scroll position: the browser's per-entry restoration, the router's `scrollTo` on navigation, and async content that grows under the restored scroll. "Scroll to top on every navigation" breaks Back; "restore always" breaks forward. Cure: branch on PUSH (go to top, after first paint) vs POP (restore the saved position for that history key), set `scrollRestoration = "manual"`, and re-apply after the data resolves — or reserve the expected height.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: a Vite + React SPA. The user scrolls a long catalog to item #400, opens the product page, presses Back — and lands on the catalog **at the top**.

</details>

## 🐛 Symptom

Scroll position on Back is wrong (top instead of remembered), or wrong in the other direction (a new page inherits the previous page's scroll). Sometimes both, depending on browser. The router's `scrollTo` calls fire at the wrong moment — before the new page has rendered its content, so the scroll lands and then the content grows and shifts.

## ⚙️ When it appears

```tsx
useEffect(() => {
  window.scrollTo(0, 0);   // ← runs on every navigation, including Back
}, [route]);
```

Plus the browser's own restoration: history entries remember scroll, and on Back the browser tries to restore it — racing the SPA's `scrollTo(0,0)` and the async content render.

## 💡 The mechanics of the bug

Three systems fight for the same scroll position:

Three systems fight for the same scroll position:

> [!IMPORTANT]
> The browser restores scroll on history traversal (`history.scrollRestoration` is `"auto"` by default), keyed per history entry.
2.  **The SPA** navigates without a document reload, so the browser's per-entry restoration may not apply — `history.pushState` navigation behaves differently from real traversal, and different engines differ in when they attempt restoration.
3.  **Async content**: the restored (or forced) scroll position refers to a document that hasn't rendered its full height yet; when images/lists load, the content moves under the restored scroll.

The `popstate`/`pageshow`-shaped signals exist, but most routers' "scroll to top on navigation" runs for *all* navigations, Back included — that's the "fixed forward, broke back" shape.

The map of the tug-of-war:

```text
user scrolls catalog to item #400
    │
    ▼
clicks an item → PUSH navigation
    │
    ▼
router: window.scrollTo(0, 0) on EVERY route change
    │
    ▼
Back → POP navigation
    │
    ├─ browser tries to restore the entry's scroll
    ├─ router's scrollTo(0,0) fires too      ← fights the restore
    └─ content hasn't rendered its height yet → restore lands wrong
    │
    ▼
catalog opens at the top     ← or mid-page on Forward, depending on who won
```

## 🔬 How we found it

```js
history.scrollRestoration;   // "auto" — browser may restore
window.addEventListener("popstate", () => console.log("popstate", scrollY));
// navigate forward, then Back: watch the sequence of scrollTo vs restore
```

In the Performance/Network panels: on Back, note whether the scroll change happens before or after the data fetch resolves — the race is visible.

> [!TIP]
> Test the full triangle: deep scroll → open item → Back → Forward, on both list and detail routes.

## 🩹 The fix

Separate the two cases and let the right system own each:

```js
if ("scrollRestoration" in history) history.scrollRestoration = "manual";

// push (new page): go to top — after the first paint, not on mount
navigate((to) => {
  if (to.action === "PUSH") requestAnimationFrame(() => window.scrollTo(0, 0));
});

// pop (Back/Forward): restore your own saved position for that key
const saved = scrollMemory.get(location.key);
if (saved) requestAnimationFrame(() => window.scrollTo(0, saved));
```

Save the position per history key on leave (`scrollMemory.set(key, scrollY)`); modern routers (React Router's `<ScrollRestoration>`, TanStack Router) implement exactly this. If content loads async, re-apply the scroll after the data resolves — or reserve the expected height so the restored position lands on the same content.

---

## ✅ Takeaways (checklist)

1.  Three owners of scroll: the browser's per-entry restoration, the router's scrollTo, and async content growth — one must win per navigation type.
2.  "Scroll to top on every navigation" breaks Back; "restore always" breaks forward. Branch on PUSH vs POP.
3.  `history.scrollRestoration = "manual"` hands ownership to the app — then the app must actually remember per history key.
4.  Restore after content has height: `requestAnimationFrame`, or after the data resolves — a restored scroll on an empty page is a no-op.
5.  Test the full triangle: deep scroll → open item → Back → Forward, on both list and detail routes.


[⬅ Back to articles](../README.md)
