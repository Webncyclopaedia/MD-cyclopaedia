[⬅ Back to articles](../README.md)


# The menu that stays open: stuck `:hover` on touch screens

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | A hover dropdown opens on the first tap and never closes; half the screen stays covered |
| **Environment** | Touch devices (iPad, Android tablets): a CSS-only `:hover` dropdown |
| **Root cause** | Touch browsers apply and pin `:hover` on tap — no "pointer left" event exists to clear it |
| **Fix in one line** | Gate hover rules behind `@media (hover: hover) and (pointer: fine)` and provide a click/focus path to the same state |

> **TL;DR:** Touch browsers apply and pin `:hover` on the first tap — and since no "pointer left the element" event exists on touch, a hover-only dropdown never closes (and the first tap can be swallowed by the state change). Cure: wrap every `:hover` rule in `@media (hover: hover) and (pointer: fine)` and open the same state via `click`/`:focus-within`, so touch and keyboard users can both reach and dismiss it.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: a Next.js store with a dropdown mega-menu that opens on `:hover`. Desktop is flawless. On iPad and Android tablets, after a customer taps the menu, it never closes — no matter where they tap afterwards. Half the screen stays covered by a dropdown that "belongs" to nobody.

</details>

## 🐛 Symptom

On a touch device, the first tap opens the hover dropdown. Tapping elsewhere does not close it. The menu only disappears after a reload or after tapping the trigger again — sometimes not even then. On desktop, the same menu closes perfectly the moment the pointer leaves.

## ⚙️ When it appears

```css
.menu-item:hover .dropdown {
  display: block;
}
```

Touch devices emulate `:hover` on first tap: the browser needs somewhere to deliver the "hover" state, and it sticks it to the tapped element. There is no "pointer left the element" event on touch, so nothing ever clears the state.

The map of the state that never resets:

```text
first tap on the menu trigger
    │
    ▼
browser applies :hover and pins it
    │
    ▼
.menu-item:hover .dropdown → display: block
    │
    ▼
user taps elsewhere on the page
    │
    ▼
no "pointer left" event exists on touch
    │
    ▼
:hover never resets → dropdown stays open     ← stuck
```

## 💡 The mechanics of the bug

> [!IMPORTANT]
> CSS `:hover` is defined for pointing devices with a hover-capable pointer. Touch screens have none, but the browser still applies `:hover` on tap — the element "captures" the hover state on the first touch and holds it until something else steals it (another tap on a hoverable element) or the page changes.

Two consequences:

1.  **The dropdown stays open** because `display: block` is pinned to a state that never resets.
2.  **The first tap can be swallowed.** The tap that should have followed a link instead only "applies" the hover state, so users tap twice to navigate — the classic double-tap-zoom cousin.

`@media (hover: hover)` exists precisely to separate these worlds.

## 🔬 How we found it

> [!TIP]
> In desktop DevTools, toggle device emulation with a touch pointer: tap the menu, then tap another item — the first menu stays open. Inspect the trigger in the Elements pane: `:hover` is still highlighted. State pinned, no event to clear it.

## 🩹 The fix

Gate hover styles to hover-capable pointers:

```css
@media (hover: hover) and (pointer: fine) {
  .menu-item:hover .dropdown {
    display: block;
  }
}
```

On touch, the menu then opens on `click` — handle both:

```tsx
<button
  onClick={() => setOpen((v) => !v)}
  onMouseEnter={() => canHover && setOpen(true)}
  onMouseLeave={() => canHover && setOpen(false)}
>
```

Or let CSS do both worlds with `:focus-within` for keyboard/touch and `:hover` for mouse. The point: hover is an enhancement, not an interaction model.

---

## ✅ Takeaways (checklist)

1.  Touch browsers apply and keep `:hover` on tap — any hover-only UI will get stuck.
2.  Wrap every `:hover` rule in `@media (hover: hover) and (pointer: fine)`.
3.  Provide a click/focus path to the same state, so touch and keyboard users can reach it and dismiss it.
4.  The first-tap-swallows-the-click effect also breaks carousels and toolbars — test on a real tablet.
5.  "It works on desktop" is not evidence for a hover dropdown; it is evidence *against* it.


[⬅ Back to articles](../README.md)
