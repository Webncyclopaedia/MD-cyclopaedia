[⬅ Back to articles](../README.md)


# The animation that played instantly: transitioning `display`

> A real-world case: a Vite + React dropdown that "animated" its open state: `.menu { transition: opacity .2s, transform .2s }` with `display: none` ↔ `display: block` toggled by a class. The menu appeared **instantly** — no fade, no slide — while the dev tools swore the transition was declared. The same menu with `visibility` animated fine. The transition never had a chance: there was no "before" state to transition from.

## Symptom

Declared CSS transitions don't animate: the element jumps between states instantly when the change involves `display` (or another non-animatable property like `content-visibility`). In DevTools the transition is listed; in reality, a display change is two separate render states with nothing between them.

## When it appears

```css
.menu {
  display: none;
  opacity: 0;
  transform: translateY(-4px);
  transition: opacity .2s, transform .2s;
}

.menu.open {
  display: block;    /* ← jumps from none to block in one frame */
  opacity: 1;
  transform: none;
}
```

`display: none` removes the element from rendering entirely — there are no computed styles to transition *from*. When `.open` lands, the element goes from "not rendered" to "rendered at final values" in a single frame; the transition on opacity/transform has no starting point and is skipped.

## The mechanics of the bug

CSS transitions interpolate between two computed states that both exist in the render tree. `display: none` unrenders the box: while hidden, its `opacity` is not computed for painting, and on re-display the first computed style is already the final one. Animating `display` itself never worked (it's discrete); the fix is to keep the element rendered and hide it by other means — or to force the browser to see the "before" state.

The classic toolkit:

- **`visibility: hidden` + `opacity: 0`** instead of `display: none`: the box stays in the tree (invisible, non-interactive with `pointer-events: none`), so transitions run; add `transition: visibility 0s .2s` so visibility flips at the end of the fade-out.
- **Two-frame class application** in JS: render with the hidden styles, then `requestAnimationFrame(() => el.classList.add("open"))` — the "before" state exists for one frame, and the transition has a starting point.
- **The modern fix**: `@starting-style` + `transition-behavior: allow-discrete` animates `display` natively (Chrome 117+, Safari 17.4+); `overlay` transitions for top-layer elements (dialogs/popovers).

## How we found it

In DevTools, toggle `.open` manually and watch the Computed panel: with `display: none` the transition never appears in the Animations panel; with `visibility` it does. Recording the toggle in the Animations panel shows "no transition started" — the whole diagnosis.

## The fix

```css
.menu {
  opacity: 0;
  transform: translateY(-4px);
  visibility: hidden;
  pointer-events: none;
  transition: opacity .2s, transform .2s, visibility 0s .2s;
}

.menu.open {
  opacity: 1;
  transform: none;
  visibility: visible;
  pointer-events: auto;
  transition: opacity .2s, transform .2s, visibility 0s 0s;
}
```

Or, on modern engines, the declarative path:

```css
.menu {
  display: none;
  transition: opacity .2s, transform .2s, display .2s allow-discrete, overlay .2s allow-discrete;
}
.menu.open { display: block; }
@starting-style { .menu.open { opacity: 0; transform: translateY(-4px); } }
```

---

## Takeaways (checklist)

1.  `display: none` unrenders the element — a transition from "not rendered" has no starting state and is skipped.
2.  The classic fix keeps the box rendered: `visibility: hidden` + `opacity: 0` + `pointer-events: none`, with a delayed visibility transition.
3.  In JS, apply the "before" state first and add the open class on the next frame (`requestAnimationFrame`) — one frame is enough for a starting point.
4.  `@starting-style` + `allow-discrete` (with `overlay` for top-layer elements) is the modern native fix — check support before shipping.
5.  "The transition is declared but the Animations panel shows nothing" is the whole diagnosis.


[⬅ Back to articles](../README.md)
