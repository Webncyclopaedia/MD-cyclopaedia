[⬅ Back to articles](../README.md)


# The headline that jumped when the font arrived: FOUT and layout shift

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | Text renders in the fallback font, then reflows when the webfont arrives — wrapping changes, buttons shift, CLS spikes; clean on repeat visits |
| **Environment** | `@font-face` without `font-display` / a metric-compatible fallback; text painted before the font finishes downloading |
| **Root cause** | The swap re-measures every painted text box — different ascent/descent/advance widths change line wrapping and element heights |
| **Fix in one line** | `font-display: optional` (or `swap` with a metric-matched fallback via `size-adjust`/overrides) + `<link rel="preload">` so the decision happens before first paint |

> **TL;DR:** Text paints immediately with the fallback while the webfont downloads; when the font arrives, every painted text box is re-measured — different metrics change wrapping and heights, and CLS spikes at the swap. Cure: `font-display: optional` eliminates the post-paint shift entirely, or `swap` with a metric-matched fallback (`size-adjust`, `ascent-override`, `descent-override`) plus font preload so the swap happens before first paint. Repeat visits hide the bug — test cold and throttled.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: a Vite + React marketing site with a custom display font loaded via `@font-face`. On first visit the page renders in the fallback font, then swaps to the brand font a second later — and the whole hero reflows: the headline wraps differently, buttons shift down, CLS metrics light up.

</details>

## 🐛 Symptom

Flash of unstyled text (FOUT): the page paints with a fallback font, then re-renders with the webfont, shifting layout around every text block. Cumulative Layout Shift spikes exactly when the font finishes loading. Repeat visits are clean (cached font), which hides the bug from developers.

## ⚙️ When it appears

```css
@font-face {
  font-family: "BrandDisplay";
  src: url("/fonts/brand.woff2") format("woff2");
  /* no font-display; no metric-compatible fallback */
}

h1 { font-family: "BrandDisplay", Georgia, serif; }
```

The fallback (Georgia) and the webfont have different metrics — the browser reserves space for the fallback's line boxes, then re-lays-out everything when the real font swaps in.

The map of the swap jump:

```text
first visit: webfont not cached
    │
    ▼
paint with the fallback font (Georgia)     ← text visible immediately
    │
    ▼
brand.woff2 finishes downloading
    │
    ▼
every painted text box is re-measured
    │
    ▼
different ascent / descent / advance widths
    │
    ▼
headline wraps differently, buttons shift down   ← the CLS spike
```

## 💡 The mechanics of the bug

Text renders immediately with the fallback while the webfont downloads (font-display's default behavior in most browsers is effectively "swap"). When the font arrives, every text box is re-measured: different ascent/descent/advance widths change line wrapping and element heights. > [!IMPORTANT]
> The layout shift is proportional to how much text is already painted and how different the metrics are.

The variables you control: **when** the swap happens (`font-display: swap | block | optional`), **how close** the fallback's metrics are to the webfont's (`size-adjust`, `ascent-override`, `ascent`/`descent` matched locally), and **whether** the font is preloaded so the swap happens before first paint.

## 🔬 How we found it

DevTools → Performance with "Web Vitals" enabled: a layout shift record at the font-arrival timestamp; click it to see the shifted elements (the headline). Lighthouse's CLS breakdown names the font swap. Network throttling to "Slow 4G" makes the shift visible to the naked eye.

> [!TIP]
> Repeat visits hide the bug (the font is cached) — test with a cold cache and throttled network, or the shift will look like a myth.

## 🩹 The fix

```css
@font-face {
  font-family: "BrandDisplay";
  src: url("/fonts/brand.woff2") format("woff2");
  font-display: optional;          /* swap only if it arrives before first paint */
  size-adjust: 105%;               /* tune the fallback to match metrics */
  ascent-override: 90%;
  descent-override: 22%;
}
```

Plus the delivery half:

```html
<link rel="preload" href="/fonts/brand.woff2" as="font" type="font/woff2" crossorigin>
```

`font-display: optional` eliminates the post-paint shift entirely (font or no font, no swap); `swap` is acceptable only with a metric-matched fallback and preloading. Generate the overrides with a tool (e.g., from the font's metrics) rather than eyeballing them — the goal is that fallback and webfont wrap text identically, so the swap is invisible.

---

## ✅ Takeaways (checklist)

1.  FOUT is a layout-shift generator: the swap re-measures every painted text box.
2.  `font-display: optional` trades "always webfont" for "never shift"; `swap` needs a metric-matched fallback to be safe.
3.  Preload the font so the decision happens before first paint, not after.
4.  `size-adjust` / `ascent-override` / `descent-override` make the fallback metric-compatible — the swap becomes invisible.
5.  Verify with CLS in Lighthouse/DevTools on a throttled network and a cold cache; repeat visits hide the bug.


[⬅ Back to articles](../README.md)
