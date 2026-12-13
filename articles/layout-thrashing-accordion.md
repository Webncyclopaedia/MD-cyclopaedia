[⬅ Back to articles](../README.md)


# The accordion that lagged: layout thrashing from read-write loops

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | Janky animation/scroll exactly where the custom positioning code runs; Performance shows a sawtooth of Recalculate Style + Layout per frame |
| **Environment** | Any loop interleaving layout reads (`offsetTop/Height`, `getBoundingClientRect`, `getComputedStyle`) with layout-invalidating writes |
| **Root cause** | A read after a write forces synchronous layout of the whole document — once per loop iteration instead of once per frame |
| **Fix in one line** | Batch reads, then writes; cache measurements across frames; prefer `ResizeObserver`/`IntersectionObserver` over polling |

> **TL;DR:** Reading a layout property after a layout-invalidating write forces synchronous reflow of the whole document — so a loop that interleaves reads and writes recomputes layout once per iteration instead of once per frame. The cost is O(document) per forced reflow, not per item. Cure: batch reads, then writes; measure once and reuse (`ResizeObserver` beats per-frame polling); prefer CSS transforms over `top/left`.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: a Vite + React dashboard where a script positions tooltips and resizes panels in a loop: read `offsetHeight`, set a style, read the next element's `offsetTop`, set another style… The page drops to 20fps while scrolling. DevTools Performance shows a waterfall of purple "Recalculate Style" blocks — one per loop iteration.

</details>

## 🐛 Symptom

Janky animation and slow scrolling exactly where the custom positioning code runs. In the Performance panel, the flame chart shows alternating style recalculation and layout blocks instead of one batch — a classic zig-zag. The code looks efficient: no loops over thousands of elements, just a dozen measurements.

## ⚙️ When it appears

```ts
items.forEach((el) => {
  const top = el.offsetTop;            // read  → invalidates nothing… yet
  el.style.transform = `translateY(${top}px)`;  // write → invalidates layout
});
// next iteration's offsetTop must RECOMPUTE the layout that was just dirtied
```

Any loop that interleaves reads of layout properties (`offsetTop/Height/Width`, `getBoundingClientRect`, `getComputedStyle`) with writes that invalidate layout (`style.*`, class changes, DOM insertions).

The map of the zig-zag frame:

```text
frame begins
    │
    ▼
read: el.offsetTop            → layout clean → cheap
    │
    ▼
write: el.style.transform     → layout invalidated (lazily)
    │
    ▼
next item: read el.offsetTop  → FORCED reflow of the whole document
    │
    ▼
… and again for every item …
    │
    ▼
N reads × full-document layout per frame   ← the sawtooth
```

## 💡 The mechanics of the bug

Browsers batch layout work: reading a layout property on a clean tree is cheap, and writing invalidates the tree *lazily*. But the moment you **read** after having **written**, the engine must synchronously recompute styles and layout to answer the read — "forced synchronous layout". Interleaved read/write sequences recompute the full layout once per iteration instead of once per frame.

> [!IMPORTANT]
> The cost multiplies with tree size: each forced reflow is O(document). A 12-item loop on a 4,000-node page performs 12 full layouts per frame.

## 🔬 How we found it

DevTools → Performance → record the interaction: look for the sawtooth of `Recalculate Style` + `Layout` pairs inside one frame; the "Layout triggered by" line names the exact read. > [!TIP]
> Chrome also flags it in the console: `[Violation] Forced reflow while executing JavaScript took Nms` — the frame is named for you.

## 🩹 The fix

Batch: read everything, then write everything.

```ts
// read phase — no writes in between
const tops = items.map((el) => el.offsetTop);

// write phase — no reads in between
items.forEach((el, i) => {
  el.style.transform = `translateY(${tops[i]}px)`;
});
```

When a loop must read-then-write per element, cache reads across frames (measure once on resize, not on every render) or use `ResizeObserver`/`IntersectionObserver` to react instead of polling. CSS transforms over `top/left`, and `will-change: transform` on the moving parts, further reduce invalidation cost.

---

## ✅ Takeaways (checklist)

1.  Interleaved layout reads and writes force synchronous reflow once per pair — the zig-zag in the Performance panel is the fingerprint.
2.  Batch reads, then writes; never mix them in one loop iteration.
3.  Measure once, reuse: `ResizeObserver` beats per-frame `offsetHeight` polling.
4.  A "small" read after a write costs a full-document layout — the loop size isn't what makes it slow, the page size is.
5.  Watch for the `[Violation] Forced reflow` console warning — it names the frame, and the profiler names the line.


[⬅ Back to articles](../README.md)
