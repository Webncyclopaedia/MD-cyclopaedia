[⬅ Back to articles](../README.md)


# The infinite scroll that stopped two screens early: IntersectionObserver and the root

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | The next-page loader never triggers (or triggers at the wrong scroll position) when the list scrolls inside a panel, modal, or app shell |
| **Environment** | `IntersectionObserver` with the default root (viewport) while the actual scrolling happens in an inner `overflow-y: auto` container |
| **Root cause** | The default root is the viewport — intersection is computed against it, not against the container the user scrolls |
| **Fix in one line** | Pass the scrolling container as `root`; add `rootMargin` to preload; `disconnect()` on cleanup |

> **TL;DR:** An `IntersectionObserver`'s default root is the viewport — a sentinel inside an inner `overflow-y: auto` container is measured against the window, so the callback fires at the wrong position or never. The fix is one property everyone forgets because the demo scrolls the document. Cure: pass the scrolling container as `root`, add `rootMargin` (infinite scroll wants "load before seen"), and `disconnect()` on cleanup — a leaked observer double-loads pages.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: a React feed using `IntersectionObserver` to load the next page when the sentinel `<div>` enters the viewport. It worked in the demo — full-page scroll. In the app the feed lives in a sidebar panel with its own `overflow-y: auto` — and the observer fired only when the sentinel was near the **window's** bottom, which the sidebar never reached. The user ran out of content two screens before the real end.

</details>

## 🐛 Symptom

The next-page loader never triggers (or triggers at the wrong scroll position) when the list scrolls inside a container: a panel, a modal, a `height: 100vh` app shell. On a plain document scroll the same code works. No errors; `IntersectionObserverEntry.isIntersecting` just never becomes `true` at the right time.

## ⚙️ When it appears

```ts
const io = new IntersectionObserver((entries) => {
  if (entries[0].isIntersecting) loadNextPage();
});
io.observe(sentinel);   // ← observed against the viewport by default
```

…while the actual scrolling happens inside `<div class="panel">` with `overflow-y: auto`.

The map of the mismatched root:

```text
sentinel at the bottom of .panel (overflow-y: auto)
    │
    ▼
new IntersectionObserver(cb) → root = null → the VIEWPORT
    │
    ▼
user scrolls the PANEL
    │
    ▼
sentinel crosses the panel's bottom edge → no callback   ← the root didn't move
    │
    ▼
callback fires only when the sentinel crosses the WINDOW's bottom
    │
    ▼
feed runs out two screens early     ← the report
```

## 💡 The mechanics of the bug

> [!IMPORTANT]
> By default, an IntersectionObserver's **root is the viewport** (technically `null` root = the top-level document viewport). Intersection is computed against that root's box — a sentinel "visible in the viewport" can still be *outside the scrollport* of the inner container the user actually scrolls, or vice versa: the sentinel can be within the viewport but below the container's visible bottom, so the callback's timing never matches the user's scrolling.

The fix is a one-property change that everyone forgets because the demo scrolls the document.

## 🔬 How we found it

Log the geometry:

```js
const io = new IntersectionObserver((entries) => {
  const e = entries[0];
  console.log(e.isIntersecting, e.rootBounds, e.boundingClientRect);
});
// rootBounds is the VIEWPORT rect — not .panel's box
```

> [!TIP]
> Log `rootBounds` first — it shows which box the observer is actually using, and the wrong box is the whole diagnosis.

Scroll the inner container: the callback doesn't fire when the sentinel crosses the panel's bottom, only when it crosses the window's.

## 🩹 The fix

Give the observer the container as root — and margins that match the intent:

```ts
const scroller = document.querySelector(".panel");
const io = new IntersectionObserver(loadNext, {
  root: scroller,          // ← intersect against the container that scrolls
  rootMargin: "400px",     // ← preload before the sentinel is visible
});
io.observe(sentinel);
```

In React, ref the scroller and create the observer in an effect keyed on it; `rootMargin` turns "load when seen" into "load before seen", which is what infinite scroll actually wants. And keep the cleanup (`io.disconnect()`) — an observer per mount leaks and double-loads.

---

## ✅ Takeaways (checklist)

1.  IntersectionObserver's default root is the viewport — for inner-scroll containers you must pass `root`.
2.  "Fires at the wrong position" for a sentinel is a root mismatch, not a logic bug.
3.  `rootMargin` preloads ahead of visibility; infinite scroll wants a margin, not a zero-margin trigger.
4.  `rootBounds` in the callback shows which box the observer is actually using — first thing to log.
5.  Disconnect observers on cleanup: a leaked observer keeps firing against a detached tree and double-loads pages.


[⬅ Back to articles](../README.md)
