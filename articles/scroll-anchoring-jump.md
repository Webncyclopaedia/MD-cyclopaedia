[⬅ Back to articles](../README.md)


# The page that yanked itself up: scroll anchoring

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | The viewport moves on its own while content above loads or collapses; the paragraph the user reads escapes under their finger |
| **Environment** | Chrome/Firefox (scroll anchoring): lazy media without reserved dimensions, or dynamic insertions/collapses above the viewport |
| **Root cause** | Anchoring compensates for layout changes above the viewport; with unsized media it over-corrects against intermediate zero-height layouts |
| **Fix in one line** | Reserve space (`width`/`height` attributes or `aspect-ratio`); `overflow-anchor: none` on the changing subtree when sizing is impossible |

> **TL;DR:** Scroll anchoring keeps what the user reads visually stable when content above the viewport changes size — but with unsized lazy media it over-corrects against intermediate zero-height layouts, and the page jumps with no user input. Cure: reserve space for every late-loading resource (`width`/`height` or `aspect-ratio`), or remove the changing subtree from anchoring with `overflow-anchor: none`. Reproduces only on a throttled network.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: a Vite + React feed where images lazy-load without fixed dimensions. A user reads halfway down, the images above finish loading, and the page **yanks the viewport up** — the paragraph the user was reading jumps out from under their finger. It also fires the other way: an above-fold banner collapses, and everything shifts down mid-scroll.

</details>

## 🐛 Symptom

The scroll position changes on its own while content loads or collapses above the viewport: the user is reading, the text under their eyes moves, the scrollbar thumb jumps. `window.scrollY` changes with no user action, sometimes repeatedly during a few seconds of loading. Notably it does **not** happen when the network is fast — which made it invisible in the office and constant on 3G.

## ⚙️ When it appears

```html
<img src="/photo.jpg" /> <!-- no width/height, no aspect-ratio -->
```

The map of the self-inflicted yank:

```text
user reads halfway down the feed
    │
    ▼
lazy image above finishes loading
    │
    ▼
flow height grows by the image height
    │
    ▼
scroll anchoring re-selects the anchor and adjusts scrollTop
    │
    ▼
compensation overshoots against intermediate zero-height states
    │
    ▼
scrollY jumps with no user input     ← the paragraph escapes the finger
```

```js
// a component above the fold that renders later:
{showBanner && <Banner />}   // mounting changes the page height
```

Chrome and Firefox implement **scroll anchoring**: when content *above* the current viewport changes size, the browser adjusts the scroll position to keep the "anchor node" — roughly, what the user is looking at — visually stable. Without reserved space, loading images shrink the flow momentarily, anchors re-select, and the compensation overshoots.

## 💡 The mechanics of the bug

> [!IMPORTANT]
> Scroll anchoring is a good feature fighting bad layout. It anchors to an element in the current viewport and, after any DOM change that would shift it, adjusts `scrollTop` to keep it in place. Two cases break the illusion:

1.  **Unsized media**: before the image loads, its box is `0px` tall; when it loads, the flow grows by the image height — but the *browser already compensated* for intermediate layout states during loading, so the final position is wrong by whatever it over-corrected.
2.  **Dynamic insertions/removals** (banners, consent dialogs, collapsed accordions): the anchor is re-chosen and the adjustment lands on a different element than the user tracks.

The `overflow-anchor` property exists to control this, and `overflow-anchor: none` on the changing subtree removes it from anchoring consideration.

## 🔬 How we found it

Throttle the network to "Slow 3G" in DevTools, scroll down a few screens, and watch `scrollY` in the console while images above finish:

```js
let y = scrollY;
setInterval(() => { if (scrollY !== y) console.log("jump", y, "→", scrollY); y = scrollY; }, 200);
// "jump 3421 → 3397" with zero user input
```

## 🩹 The fix

Reserve space so the flow never changes size:

```css
img, video, iframe {
  aspect-ratio: attr(width) / attr(height); /* or set per component */
}
```

```html
<img src="/photo.jpg" width="800" height="600" alt="…" />
<!-- or style="aspect-ratio: 4 / 3" with width: 100% -->
```

Surgical options when the changing element is legitimate:

```css
.banner-zone { overflow-anchor: none; }  /* don't anchor to the banner */
```

> [!CAUTION]
> `overflow-anchor: none` on `html` disables the feature entirely (Firefox users know it) — a blunt instrument; prefer fixed dimensions. The `content-visibility: auto` sections need the same reservation via `contain-intrinsic-size`.

---

## ✅ Takeaways (checklist)

1.  Scroll anchoring compensates for layout changes above the viewport — with unsized media it over-corrects and the page jumps.
2.  Reserve space for every late-loading resource: `width`/`height` attributes or `aspect-ratio`.
3.  `overflow-anchor: none` on the changing subtree (or on `html`) removes it from anchoring; prefer sizing to disabling.
4.  Only throttled-network testing reproduces it; fast Wi-Fi hides the intermediate layouts that cause the overshoot.
5.  The user-visible metric is simple: while reading, the text under your eyes must never move — test by reading your own feed on 3G.


[⬅ Back to articles](../README.md)
