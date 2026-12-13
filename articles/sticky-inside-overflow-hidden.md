[⬅ Back to articles](../README.md)


# The header that never stuck: `position: sticky` inside an `overflow: hidden` ancestor

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | The sticky header scrolls away with the content; computed `position` is still `sticky`; it sticks again on a different parent |
| **Environment** | Any sticky element with an `overflow: hidden/auto/scroll` ancestor (the classic: `overflow: hidden` added "to clip rounded corners") |
| **Root cause** | Sticky is relative to the nearest scrolling ancestor — an overflow ancestor hijacks the context, and if it never scrolls, sticky never activates |
| **Fix in one line** | `overflow: clip` on the ancestor (clips without a scroll container); keep sticky as a direct child of the content that actually scrolls |

> **TL;DR:** `position: sticky` sticks relative to the nearest scrolling ancestor. An `overflow: hidden/auto/scroll` between the element and the page hijacks that context — and if that ancestor never scrolls, sticky has nothing to stick within and behaves like a static block (computed `position` stays `sticky` in DevTools, which proves nothing). Cure: `overflow: clip` clips without creating a scroll container, and sticky is bounded by its parent's box — keep the wrapper tall.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: Vite + React admin, a table with a sticky column header (`position: sticky; top: 0`). It worked on the page it was built on. Then the card wrapper got `overflow: hidden` "to clip rounded corners" — and the header stopped sticking everywhere the card was used. The CSS said sticky; the layout said no.

</details>

## 🐛 Symptom

The element with `position: sticky` scrolls away with the content instead of sticking to its threshold. No error, and in DevTools the computed `position` is still `sticky`. Moving the element to a different parent makes it stick again.

## ⚙️ When it appears

```css
.card {
  overflow: hidden;   /* ← the culprit: clips corners, kills sticky */
}

.card__header {
  position: sticky;
  top: 0;
}
```

Sticky works relative to its **nearest scrolling ancestor**. `overflow: hidden` (like `auto` and `scroll`) creates a scroll container — so the sticky element now sticks relative to that container's scrollport. If the container itself never scrolls (its content fits, or it's exactly the height of the card), the element has nothing to stick within and behaves like a static block.

The map of the hijacked context:

```text
.card { overflow: hidden }   +   .card__header { position: sticky; top: 0 }
    │
    ▼
nearest scrolling ancestor of the header = .card
    │
    ▼
.card never scrolls (content fits its height)
    │
    ▼
sticky has nothing to stick within
    │
    ▼
header behaves as a static block   ← scrolls away with the page
```

## 💡 The mechanics of the bug

> [!IMPORTANT]
> `sticky` is positioned relative to the nearest ancestor with a scrolling mechanism, and it only "sticks" while that ancestor is being scrolled and the element's box is inside it. Two classic kill conditions:

1.  **An `overflow: hidden/auto/scroll` ancestor** becomes the scroll context; if that ancestor doesn't scroll, sticky never activates.
2.  **The sticky element's parent ends** — sticky is bounded by its parent's box: once the parent scrolls out, the element goes with it. A sticky header inside a short wrapper can't stick through the whole table.

`overflow: clip` is the modern escape: it clips without creating a scroll container, so sticky survives.

## 🔬 How we found it

In DevTools, check the computed overflow of every ancestor of the sticky element:

```js
let node = document.querySelector(".card__header").parentElement;
while (node) {
  const o = getComputedStyle(node).overflow;
  if (o !== "visible") console.log(node.className, o);
  node = node.parentElement;
}
// .card hidden   ← found it
```

> [!TIP]
> The control experiment: set `overflow: visible` on `.card` — the header sticks again instantly (and the rounded-corner clipping moves to an inner wrapper).

## 🩹 The fix

```css
.card {
  overflow: clip;      /* clips without a scroll container */
}
/* or clip an inner wrapper and leave the sticky context intact */
```

If the ancestor genuinely must scroll (a modal body), that's fine — sticky works *within* it; just make sure the sticky element is a direct child of the scrolling content, and that its parent spans the full scrollable area.

---

## ✅ Takeaways (checklist)

1.  `position: sticky` sticks relative to the nearest scrolling ancestor — any `overflow: hidden/auto/scroll` between the element and the intended context hijacks it.
2.  `overflow: clip` clips without creating a scroll container — the modern replacement for the "hidden corners" habit.
3.  Sticky is bounded by its parent: a header can never stick past its wrapper's bottom edge.
4.  Computed `position: sticky` in DevTools proves nothing; walk the ancestor overflow chain instead.
5.  "Add overflow: hidden to fix a layout bug" is the most common way this bug is introduced — usually by a different, already-shipped developer.


[⬅ Back to articles](../README.md)
