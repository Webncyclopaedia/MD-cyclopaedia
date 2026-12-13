[⬅ Back to articles](../README.md)


# The tab order that jumped: positive `tabindex`

> A real-world case: a Vite + React marketing page. A designer wanted the newsletter form focused first, so the inputs got `tabindex="1"` and `"2"`; a modal got `"3"`; everything else stayed default. Keyboard users pressing Tab got: newsletter (1), email (2)… then the **modal's close button**, then the page content — a shuffled loop. A focus-trapped modal released focus into the middle of a form. The DOM said one order; the Tab key said another.

## Symptom

Tab order doesn't match visual/DOM order: focus jumps around the page in an order only the `tabindex` numbers know. Focus can land on elements visually "behind" others (hidden sections, off-canvas panels). Screen-reader users and keyboard users experience a page different from the one sighted mouse users see.

## When it appears

```html
<input tabindex="1" />   <!-- newsletter email: focused "first" -->
<input tabindex="2" />   <!-- newsletter submit -->
<dialog tabindex="3">…</dialog>
<input />                <!-- everything else: default order, AFTER all positive -->
```

Any positive `tabindex` value. They're almost always added with the intent "this should be focused first" — and they deliver "this entire subtree comes last".

## The mechanics of the bug

Tab order is defined in two passes: first all elements with a **positive** `tabindex`, in ascending numeric order (ties by DOM order); then everything else — links, buttons, inputs, and `tabindex="0"` items — in DOM order. So one `tabindex="1"` reshuffles the page: its subtree moves to the front of the tab sequence, and the "default" majority moves behind it.

The values are also a maintenance trap: inserting a new field with `tabindex="2"` between existing `1` and `2` requires renumbering everything after it — an edit that can't survive a refactor, and doesn't exist in any design-system component.

## How we found it

Tab through the page with the keyboard: the order mismatch is audible/visible in seconds. DevTools → Elements has no "tab order" view by default, but the Accessibility panel shows the focusable order per subtree; automated checks (axe, Lighthouse) flag `tabindex` values above 0 directly.

## The fix

- **Delete positive values** — reorder the **DOM** to match the intended order, since DOM order is both the tab order and the screen-reader reading order.
- If an element must be focused on mount/modal open, do it in JS: `ref.current.focus()` in the open handler — explicit, testable, no global reordering.
- `tabindex="0"` is for making custom widgets (divs with click handlers) focusable; `tabindex="-1"` is for programmatically focusable but not tab-stoppable elements (modal containers, closed accordion panels).

The rule of thumb that survives review: **positive `tabindex` is always a bug** — the fix is DOM order or explicit focus management in JS.

---

## Takeaways (checklist)

1.  Positive `tabindex` reshuffles the whole page: its subtree goes to the front of the tab sequence, everything else goes behind it.
2.  Tab order = positive values ascending, then DOM order — visual order is irrelevant.
3.  "Focus it first" is solved with `element.focus()` in the open/mount handler, not with numbers.
4.  `tabindex="0"` makes custom widgets focusable; `-1` enables programmatic focus without tab-stopping.
5.  Axe/Lighthouse flag `tabindex > 0`; a keyboard pass through the page confirms in seconds.


[⬅ Back to articles](../README.md)
