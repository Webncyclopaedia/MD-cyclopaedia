[⬅ Back to articles](../README.md)


# The layout that was always 15px too wide: `100vw` includes the scrollbar

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | A horizontal scrollbar on every vertically scrollable page; the offending elements are exactly one scrollbar-width too wide |
| **Environment** | `width: 100vw` on flow content (heroes, full-bleed sections) on pages that scroll vertically |
| **Root cause** | `100vw` is defined against the viewport *including* the scrollbar, while `%` excludes it — so `100vw` overflows by the scrollbar width, and the resulting horizontal scrollbar is self-sustaining |
| **Fix in one line** | `width: 100%` for flow content; fixed overlays via `inset: 0`; `scrollbar-gutter: stable` for pages that oscillate |

> **TL;DR:** `100vw` is defined against the viewport *including* the vertical scrollbar, while `%` widths resolve against the content box *excluding* it — so a `100vw` element overflows by the scrollbar width, creating exactly the horizontal scrollbar whose existence makes `100vw` wrong. A self-sustaining loop that hides on short pages. Cure: `width: 100%` for flow content, `position: fixed; inset: 0` for true overlays, and `scrollbar-gutter: stable` where the page toggles between scrollable and not.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: a Vite + React landing. A hero section set to `width: 100vw` — "full viewport width, simple". On any page that scrolls vertically, a horizontal scrollbar appears: the layout is exactly the width of the vertical scrollbar too wide.

</details>

## 🐛 Symptom

A horizontal scrollbar appears on every page tall enough to scroll vertically, and disappears when the content is short. The offending elements (heroes, full-bleed sections) are each exactly one scrollbar-width too wide. Measuring in DevTools: `100vw` is larger than `document.documentElement.clientWidth` by the scrollbar width.

## ⚙️ When it appears

```css
.hero {
  width: 100vw;            /* ← viewport *including* the scrollbar */
}
```

`100vw` means 100% of the **initial containing block's width** — and per spec that includes the vertical scrollbar's width when one is (or may be) shown. `%` widths, by contrast, resolve against the containing block **excluding** the scrollbar. So `100vw > 100%` on any scrollable page.

## 💡 The mechanics of the bug

> [!IMPORTANT]
> `vw` units are defined against the viewport *including* the scrollbar area. The vertical scrollbar eats 10–17px of the content area (per platform/browser), but `100vw` doesn't know that. An element sized `100vw` inside that narrower content area overflows by the scrollbar width — creating exactly the horizontal scrollbar whose existence justifies `100vw` being wrong. A self-sustaining loop, and a layout that is "always a few px too wide".

Classic trigger: a page that mostly fits (no scrollbar) but has one long section — the hero is fine on the short pages, and breaks on the long one.

The map of the self-sustaining loop:

```text
page tall enough to scroll vertically
    │
    ▼
vertical scrollbar takes ~15px of the content area
    │
    ▼
100vw = 1300          (viewport, scrollbar included)
    │
    ▼
content box = 1285    (what % resolves against)
    │
    ▼
hero: 1300 inside 1285 → 15px overflow
    │
    ▼
horizontal scrollbar appears   ← whose existence justifies 100vw being wrong
```

## 🔬 How we found it

```js
document.documentElement.clientWidth;    // 1285 (content area, no scrollbar)
innerWidth;                              // 1300 (includes scrollbar)
// hero computed width: 1300 → 15px wider than its container
```

> [!TIP]
> Compare `documentElement.clientWidth` with `innerWidth` — the difference is the scrollbar width, and that one line is the diagnosis.

## 🩹 The fix

Use the units that resolve against the real content box:

```css
.hero { width: 100%; }                  /* inside the normal flow — usually the whole answer */
/* or opt out of the parent's width for full-bleed inside a centered container: */
.full-bleed {
  width: 100vw;
  margin-left: calc(50% - 50vw);        /* centered trick — only if overflow is managed */
}
```

For genuinely fixed-to-viewport overlays (modals, drawers), `position: fixed; inset: 0` beats `100vw`. If a design system insists on `vw`, set `scrollbar-gutter: stable` so the scrollbar space is always reserved — the page stops oscillating between widths as content length changes.

---

## ✅ Takeaways (checklist)

1.  `100vw` includes the vertical scrollbar's width; `100%` excludes it — on any scrollable page they differ.
2.  The horizontal scrollbar caused by `100vw` is self-sustaining: its existence is what makes `100vw` wrong.
3.  Default to `width: 100%` for flow content; reserve `vw` for fixed overlays (`inset: 0`).
4.  The full-bleed `calc(50% - 50vw)` trick works only with managed overflow — know what you're enabling.
5.  `scrollbar-gutter: stable` ends width oscillation on pages that toggle between scrollable and not.


[⬅ Back to articles](../README.md)
