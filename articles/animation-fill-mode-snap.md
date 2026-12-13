[⬅ Back to articles](../README.md)


# The toast that snapped back: missing `animation-fill-mode`

> A real-world case: a Vite + React admin with a CSS keyframe toast — slides in from the right, fades in. It worked in the demo. In the app it played and **snapped back** to its original (off-screen, transparent) position for a split second before the JS removed it. On slow devices the snap-back was a full flash of the pre-animation state.

## Symptom

A CSS animation plays correctly and then, at its end, the element visibly jumps back to its pre-animation state (opacity 0, translated away, wrong color) until the element is removed or a class changes. Re-firing the animation sometimes hides the flash because a new animation starts immediately.

## When it appears

```css
.toast {
  animation: slide-in 0.3s ease;
  /* no animation-fill-mode → after the animation, the base styles apply again */
}

@keyframes slide-in {
  from { transform: translateX(120%); opacity: 0; }
  to   { transform: translateX(0);    opacity: 1; }
}
```

The base styles of `.toast` don't include the "to" state (`opacity: 1; transform: none`), so the moment the animation ends, the element returns to them.

## The mechanics of the bug

CSS animations apply their keyframe values **only while running**. After the last iteration, the element reverts to its computed base styles unless `animation-fill-mode` extends the final keyframe: `forwards` holds the end state, `backwards` applies the first keyframe during any delay, `both` does both. The classic mistake: the "to" state exists only in `@keyframes`, not in the element's own styles — so the animation is the *only* thing holding the element in place.

The related trap: JS removes the element `setTimeout(..., 300)` — a race with the animation's actual end, especially if the animation is delayed or the frame budget stretches. The element's removal should be driven by `animationend`, not by a timer that guesses the duration.

## How we found it

In DevTools, pause on the element at animation end (or slow the animation to 3s in the Animations panel): the snap-back becomes a slow, obvious jump. In the Elements pane, after the animation ends, the Computed styles show the base `opacity: 0` — the state the element "returns" to.

## The fix

```css
.toast {
  animation: slide-in 0.3s ease forwards;
  /* and, for robustness, mirror the end state in base styles: */
  opacity: 1;
  transform: none;
}
```

Two belts: `forwards` holds the end state, and mirroring the end values in the base styles removes the dependency on the animation entirely. Drive removal from the event:

```js
toast.addEventListener("animationend", () => toast.remove(), { once: true });
```

---

## Takeaways (checklist)

1.  Keyframe values apply only while the animation runs — after it ends, base styles return unless `animation-fill-mode` holds them.
2.  If the "to" state exists only in `@keyframes`, the element's rest state is the bug; mirror the end values in the base styles.
3.  `forwards` holds the final state; `both` also covers delayed starts (`backwards`).
4.  Remove animated elements on `animationend`, never on a `setTimeout` guess of the duration.
5.  Slow the animation in the Animations panel to see the snap-back that's invisible at 0.3s.


[⬅ Back to articles](../README.md)
