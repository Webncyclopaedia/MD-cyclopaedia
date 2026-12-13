[⬅ Back to articles](../README.md)


# The gap that disappeared: margin collapse

> A real-world case: a Vite + React card list. Each card had `margin-top: 24px` for spacing from its neighbor, and the section wrapper had `padding: 24px`. On screen the first card sat **flush** against the section's top — the card's margin-top and the wrapper's padding didn't add up; the margin simply wasn't there. Adding `overflow: hidden` "fixed" it, nobody knew why, and the comment said "magic".

## Symptom

Vertical margins between a parent and its first/last child, or between adjacent siblings, appear to vanish or merge: the gap is smaller than the sum of the declared margins. Horizontal margins never collapse. The bug appears and disappears with innocuous changes (`border`, `padding`, `display: flex` on the parent) — the "magic fix" nobody can explain.

## When it appears

```html
<section style="padding: 24px 0">
  <article style="margin-top: 24px">Card 1</article>   <!-- margin collapses through -->
  <article style="margin-top: 24px">Card 2</article>
</section>
```

Vertical margins of **block-level elements in normal flow** collapse in three cases: adjacent siblings (the larger wins), parent and first/last child (the margin "escapes" the parent), and empty blocks. A parent with `padding-top` between itself and the child's margin stops the collapse — margins don't collapse through padding, borders, or flex/grid formatting contexts.

## The mechanics of the bug

In normal block flow, adjoining vertical margins are *merged* by the box model — `24px + 24px` between siblings renders as 24px, not 48px, and a child's top margin is not "inside" the parent: it collapses through the parent's edge and pushes the *parent* down. That's why the first card looked flush against a padded section: the padding was there, but the card's margin escaped above it (through the top edge) and the visual gap shrank.

Flex and grid containers never collapse margins between their children — which is why switching a wrapper to `display: flex` "fixes" spacing bugs and muddies the mental model. `overflow: hidden/auto` on the parent also prevents collapse-through, which is the "magic fix" in the case above.

## How we found it

DevTools: select the first card — the Computed panel shows `margin-top: 24px`, while the Layout overlay shows no gap above it. Toggle a 1px border on the section: the gap appears (the border blocks collapse-through). That experiment is the whole explanation.

## The fix

Modern layouts sidestep the whole class:

```css
.cards {
  display: flex;            /* or grid */
  flex-direction: column;
  gap: 24px;                /* no margins, no collapsing */
}

.cards > * { margin: 0; }   /* remove the legacy margins */
```

If normal flow must stay: replace inter-block margins with `padding` on a container, or accept collapse semantics deliberately (it's why `<p>` spacing doesn't double). The `overflow: hidden` trick works but carries the sticky/scroll-container side effects (see the sticky article in this series).

---

## Takeaways (checklist)

1.  Vertical margins of adjacent siblings and parent/first-child pairs collapse — the larger wins; horizontal margins never collapse.
2.  A child's top margin can escape through the parent's edge: the parent moves down, the "gap" inside shrinks.
3.  Padding, borders, flex/grid contexts and `overflow ≠ visible` on the parent all block collapse — that's why "random" fixes work.
4.  `gap` in flex/grid is the modern answer: spacing without margins, no collapsing semantics at all.
5.  "It fixed itself when I added a border" is not a mystery — it's margin collapse being blocked.


[⬅ Back to articles](../README.md)
