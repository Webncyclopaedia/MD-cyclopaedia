[⬅ Back to articles](../README.md)


# The toolbar that grew margins: flex `gap` in old Safari

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | On Safari ≤ 14, flex children render flush together — no spacing; grid `gap` on the same page works |
| **Environment** | Safari < 14.1 (frozen corporate iPads, old macOS): `display: flex` + `gap` |
| **Root cause** | WebKit implemented `gap` for grid years before flexbox; the flex algorithm silently ignores it — computed styles may even report the value |
| **Fix in one line** | A composing fallback: `@supports not (gap)` sets `gap: 0` + margins on adjacent siblings, or plain `margin` on `:not(:first-child)` |

> **TL;DR:** `gap` support is per layout mode in WebKit: grid since 10.1, flexbox only since Safari 14.1 — so on frozen corporate fleets a flex `gap` silently does nothing while a grid `gap` works on the same page, and `getComputedStyle` may even report the value. Cure: a fallback that composes — `@supports not (gap)` sets `gap: 0` and adds margins to adjacent siblings — or universal margins on `:not(:first-child)`. Never bolt margins on without zeroing `gap`, or modern browsers double-space.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: a Vite + React app whose customer base includes a fleet of corporate iPads stuck on an old Safari (14.x). The action toolbar — buttons laid out with `display: flex; gap: 12px` — renders with buttons touching edge-to-edge on those devices, and with visible gaps everywhere else. A "fix" with negative margins then double-spaces the toolbar on modern browsers.

</details>

## 🐛 Symptom

On Safari ≤ 14, flex containers with `gap` render children flush together — no spacing at all. Grid `gap` on the same page works. No error, no fallback styles visible; the toolbar just looks cramped, and long button labels merge into one grey blob.

## ⚙️ When it appears

```css
.toolbar {
  display: flex;
  gap: 12px;      /* ignored by Safari 14 in flexbox */
}

.grid {
  display: grid;
  gap: 12px;      /* works in Safari 14 */
}
```

The support matrix is asymmetric and that's the trap: `gap` in **grid** shipped in Safari 10.1, `gap` in **flexbox** only in **Safari 14.1** (April 2021). Old iPads stuck on iOS 14.4- Safari 14.0 and corporate images of macOS with Safari 14 are exactly the population that hits it.

The map of the silent ignore:

```text
.toolbar { display: flex; gap: 12px }
    │
    ▼
WebKit parses gap — a valid property
    │
    ▼
flex layout algorithm (Safari < 14.1) does not consume it
    │
    ▼
no error, no fallback value; getComputedStyle may report "12px"
    │
    ├── .grid on the same page: gap WORKS    ← the confusing part
    │
    ▼
children render flush, margin: 0             ← the grey blob toolbar
```

## 💡 The mechanics of the bug

`gap` was defined for grid first, and browser engines implemented it there years before extending it to flex layout. Until 14.1, WebKit parsed `gap` in a flex container (it's a valid property — it applies to multi-column too) but the flex layout algorithm didn't consume it, so it silently does nothing. There is no error, no fallback value, no way to detect it from computed styles — `getComputedStyle(el).gap` may even report `"12px"`.

> [!WARNING]
> The margin "fix" people then apply (`margin-right: 12px` on every child) double-spaces on modern browsers unless combined with `gap: 0` and media queries — a matrix of overrides that rots.

## 🔬 How we found it

Check the exact engine version on a stuck device, or in DevTools device emulation with an old Safari user agent — computed `gap` lies, the layout doesn't. > [!TIP]
> The render test is one line: a flex row of two boxes with `gap: 12px`, measured with `getBoundingClientRect()` — a zero distance between boxes is the fingerprint.

## 🩹 The fix

Use margin fallback that *composes* with gap:

```css
.toolbar {
  display: flex;
  gap: 12px;
}

/* fallback only where gap doesn't apply to flex */
@supports not (display: flex) and (gap: 12px) {
  .toolbar { gap: 0; }
  .toolbar > * + * { margin-left: 12px; }
}
```

Or sidestep entirely: `margin` on children with `:not(:first-child)`, which works identically in every browser — less elegant, universally correct. If the fleet is known and finite (corporate iPads), a UA-based class on `<html>` keeps the hack contained and removable.

The durable answer: track the fleet's Safari version, and delete the fallback when the last 14.x device dies.

---

## ✅ Takeaways (checklist)

1.  `gap` support is per-layout-mode: grid yes since 2016, flexbox only Safari 14.1+ — never assume one implies the other.
2.  `getComputedStyle().gap` can report a value the layout ignores; only box measurements tell the truth.
3.  Compose fallbacks with `@supports not (... gap ...)` and set `gap: 0` in the fallback, or you get double spacing on modern browsers.
4.  Margin-based fallback on `* + *` (or `:not(:first-child)`) is the universally working alternative.
5.  Corporate device fleets are frozen at old Safari versions — support policy needs their OS matrix, not the latest caniuse numbers.


[⬅ Back to articles](../README.md)
