[⬅ Back to articles](../README.md)


# The focused input that hid under the keyboard: iOS and the scroll that never happened

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | On iPhone, a focused input in the lower half of the form stays behind the keyboard; the user types blind; Android scrolls it into view |
| **Environment** | iOS Safari: an app-shell layout (`height: 100%; overflow: hidden` on body, an inner scrolling container) |
| **Root cause** | The iOS keyboard is an overlay (layout viewport unchanged) and Safari's focus reveal targets the document scroller — which inner-scroll layouts defeat |
| **Fix in one line** | Scroll the container that actually scrolls, using `visualViewport` geometry, after a short delay for the keyboard animation |

> **TL;DR:** On iOS the keyboard is an overlay: the layout viewport keeps its size, so a focused field can be perfectly "on the page" and under the keyboard at once — and Safari's automatic reveal targets the document scroller, which an app-shell layout (`height: 100%; overflow: hidden` + inner scroller) defeats. Cure: scroll the container that actually scrolls the focused field by the difference to the keyboard's top edge (`visualViewport` geometry), delayed a beat so the keyboard animation and Safari's own attempt run first.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: a Vite + React checkout. On Android everything is fine — the browser scrolls the focused field into view. On iPhone, tapping a field in the lower half of the form leaves it **behind the keyboard**: the user types blind. The layout is correct, the field is visible on screen — but under the overlay.

</details>

## 🐛 Symptom

On iOS Safari, focusing an input near the bottom of the page does not scroll it into the visible area above the keyboard. The page may not scroll at all (if the body is locked or `height: 100%`), or scrolls by the wrong amount. `window.innerHeight` stays the full height — iOS does not resize the layout viewport for the keyboard, it overlays it.

## ⚙️ When it appears

```css
html, body {
  height: 100%;
  overflow: hidden;   /* an app-like shell: no document scrolling */
}
.app {
  height: 100%;
  overflow-y: auto;   /* the inner container scrolls instead */
}
```

iOS scrolls the **document** to reveal the focused field. If the document doesn't scroll (an app-shell layout with an inner scrolling container), the browser's built-in reveal does nothing.

## 💡 The mechanics of the bug

Two facts stack:

1.  On iOS the keyboard is an overlay: the layout viewport keeps its size, and the focused element can sit outside the *visual* viewport while being perfectly inside the layout viewport.
2.  Safari's automatic "scroll the focused element into view" targets the document scroller. In an inner-scroll-container layout, that scroller is not the document, so the reveal either no-ops or scrolls the wrong container.

> [!IMPORTANT]
> On iOS the keyboard is an overlay: the layout viewport keeps its size, and the focused element can sit outside the *visual* viewport while being perfectly inside the layout viewport.

The map of the blind typing:

```text
tap an input in the lower half of the form
    │
    ▼
iOS keyboard slides up as an OVERLAY
    │
    ▼
layout viewport unchanged: window.innerHeight = 844
    │
    ▼
visual viewport shrinks: visualViewport.height ≈ 445
    │
    ▼
Safari's reveal targets the DOCUMENT scroller
    │
    ▼
app shell: the document never scrolls → no reveal   ← user types blind
```

The companion trap: reading `window.innerHeight` tells you nothing about what the user can see — `visualViewport.height` (shrunken by the keyboard) and `visualViewport.offsetTop` are the honest numbers.

## 🔬 How we found it

On a device (or simulator with a software keyboard):

```js
window.innerHeight;              // 844 — unchanged
visualViewport.height;           // 445 — the real visible area
visualViewport.offsetTop;        // how far the "camera" moved
document.activeElement.getBoundingClientRect().bottom; // below visualViewport.height → hidden
```

## 🩹 The fix

Scroll the container that actually scrolls, with the numbers that are actually true:

```ts
function revealFocusedField() {
  const el = document.activeElement;
  if (!(el instanceof HTMLElement)) return;
  const vv = window.visualViewport;
  const kbTop = vv.offsetTop + vv.height;      // top edge of the keyboard overlay
  const r = el.getBoundingClientRect();
  if (r.bottom > kbTop) {
    (scrollContainerOf(el) ?? document.scrollingElement)
      ?.scrollBy({ top: r.bottom - kbTop + 12, behavior: "instant" });
  }
}
document.addEventListener("focusin", () => setTimeout(revealFocusedField, 300));
```

> [!TIP]
> The 300ms grace is not magic: iOS runs its own scroll-into-view attempt and the keyboard animation first — fire the correction after both. Alternatives: give the document back its scroll (drop the app-shell `height: 100%; overflow: hidden`) so Safari's native reveal works, or switch the layout to `interactive-widget=resizes-content`-style behavior where supported.

---

## ✅ Takeaways (checklist)

1.  iOS keyboard is an overlay: the layout viewport doesn't resize, and `window.innerHeight` lies — read `visualViewport`.
2.  Safari's automatic focus reveal targets the document scroller; inner-scroll-container layouts defeat it.
3.  Scroll the container that actually scrolls the focused field — `scrollBy` the difference to the keyboard's top edge.
4.  Delay the correction a beat: the keyboard animation and Safari's own attempt run first.
5.  Test forms on the bottom half of the screen on a real iPhone; desktop emulators don't reproduce the overlay geometry.


[⬅ Back to articles](../README.md)
