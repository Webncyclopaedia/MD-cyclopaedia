[⬅ Back to articles](../README.md)


# The modal that scrolled away: `position: fixed` inside a transformed ancestor

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | A `position: fixed` modal covers the card instead of the viewport and scrolls away with the page — intermittently, depending on hover |
| **Environment** | Any browser: a fixed modal nested inside an ancestor with `transform` (also `filter`, `backdrop-filter`, `perspective`, `will-change`, `contain: paint`) |
| **Root cause** | A transformed ancestor becomes the containing block for `fixed` descendants — `fixed` is viewport-relative only until then |
| **Fix in one line** | Render overlays into `document.body` via `createPortal`; keep animations off ancestors of fixed elements |

> **TL;DR:** `position: fixed` positions against the viewport only until some ancestor creates a containing block — `transform`, `filter`, `backdrop-filter`, `perspective`, `will-change`, `contain: paint` all do it silently. A hover animation on a card makes the bug intermittent: the modal is "fixed" exactly while the pointer hovers. Cure: render overlays into `document.body` (`createPortal`) and audit decorative transforms on wrappers that contain fixed descendants.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: Vite + React marketing site, desktop. A product card has a subtle hover scale. Inside the card there is a "Details" button that opens a full-screen modal with `position: fixed; inset: 0`. On the first card it covers the viewport. On the second — it renders as a small box floating where the card is, scrolling away with the page. Same component, same CSS, different behaviour.

</details>

## 🐛 Symptom

The modal does not cover the viewport. It positions itself relative to the card, as if `fixed` were `absolute`. Scroll the page and the "fixed" overlay moves with the content. In DevTools the computed position is still `fixed`, and no CSS rule overrides it.

## ⚙️ When it appears

The card carries an innocent decoration:

```css
.card {
  transition: transform 0.2s;
}

.card:hover {
  transform: translateY(-4px) scale(1.02); /* ← the culprit */
}
```

```tsx
<article className="card">
  <button onClick={open}>Details</button>
  {open && <div className="modal">…</div>} {/* position: fixed; inset: 0 */}
</article>
```

Open the modal while the pointer is still over the card, and the card's hover transform is active.

The map of where "fixed" stops meaning fixed:

```text
pointer enters the card
    │
    ▼
.card gets transform: translateY(-4px) scale(1.02)
    │
    ▼
.card becomes the CONTAINING BLOCK for fixed descendants
    │
    ▼
user clicks "Details" → modal: position: fixed; inset: 0
    │
    ▼
inset: 0 resolves against .card's box, not the viewport
    │
    ▼
modal floats where the card is, scrolls away   ← "fixed" that isn't
```

## 💡 The mechanics of the bug

`position: fixed` positions an element against the viewport — but only when no ancestor establishes a **containing block** for it. > [!IMPORTANT]
> Per the CSS transform spec, any ancestor with a `transform` other than `none` becomes the containing block for its `fixed` and `absolute` descendants. The fixed element is positioned relative to that ancestor's padding box, and scrolls with it.

The same happens with `filter`, `backdrop-filter`, `perspective`, `contain: paint`, and `will-change: transform` — the usual "performance tuning" leftovers. So the modal is not broken: it is faithfully positioned inside a coordinate system the author never meant to create.

The hover interaction makes it intermittent: the transform exists only while the pointer hovers the card, so the bug "comes and goes", which is exactly what makes it look like a race condition.

## 🔬 How we found it

In DevTools, click the modal, walk up the ancestor chain and look for non-`none` transforms:

```js
let node = document.querySelector(".modal").parentElement;
while (node) {
  const t = getComputedStyle(node).transform;
  if (t !== "none") console.log(node.className, t);
  node = node.parentElement;
}
// .card matrix(1, 0, 0, 1.02, 0, -4)
```

> [!TIP]
> The control experiment: in the Styles pane, untick `transform` on `.card` — the modal instantly covers the viewport.

## 🩹 The fix

Render the modal outside the transformed subtree — into `document.body`:

```tsx
import { createPortal } from "react-dom";

{open && createPortal(<div className="modal">…</div>, document.body)}
```

Now no ancestor transform can become its containing block. Alternatively, move the hover animation to an inner wrapper that contains no fixed descendants, or drop the transform and animate `translate`-free properties (a `box-shadow` change carries no containing-block semantics).

---

## ✅ Takeaways (checklist)

1.  `position: fixed` is viewport-relative only until some ancestor creates a containing block: `transform`, `filter`, `backdrop-filter`, `perspective`, `will-change`, `contain: paint`.
2.  Hover/animation transforms make the bug intermittent — a modal "sometimes fixed, sometimes absolute" is this bug until proven otherwise.
3.  Portals (`createPortal`, Vue `Teleport`, Angular `DomPortalOutlet`) are the standard cure: overlays don't belong inside decorated cards.
4.  `fixed` inside a transformed ancestor also loses viewport units: `inset: 0` covers the ancestor, not the screen.
5.  Audit decorative transforms on cards and wrappers — they are the most common silent containing-block generators.


[⬅ Back to articles](../README.md)
