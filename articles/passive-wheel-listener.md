[⬅ Back to articles](../README.md)


# The custom scroll that broke the page: passive wheel listeners

> A real-world case: a Vite + React app with a custom horizontal timeline. A `wheel` listener intercepted vertical-scroll-over-timeline to pan horizontally: `container.addEventListener("wheel", (e) => { e.preventDefault(); pan(e.deltaY) })`. It worked — and **all scrolling on the page started janking**: the console filled with `[Intervention] Unable to preventDefault inside passive event listener`, and the preventDefault did nothing on some machines after a browser update.

## Symptom

Two shapes of the same bug: either `e.preventDefault()` inside a `wheel`/`touchmove` listener silently does nothing (the page scrolls anyway, console warns about passive listeners), or — after the listener was made non-passive explicitly — every scroll frame janks, because the browser must wait for the handler to finish before it can scroll.

## When it appears

```ts
container.addEventListener("wheel", (e) => {
  e.preventDefault();   // ← silently ignored: the listener is passive by default
  pan(e.deltaY);
});
```

Chrome (since 56) and Firefox mark `wheel`/`mousewheel`/`touchstart`/`touchmove` listeners on `window`, `document` and `body` as **passive by default** — `preventDefault` is ignored and a console intervention warning appears. The developer's fix — `{ passive: false }` — restores preventDefault and *destroys* scroll performance: now every scroll gesture waits for the main thread.

## The mechanics of the bug

Scrolling is on the compositor thread: the browser can scroll at 60fps even when the main thread is busy. `preventDefault` inside a wheel handler means "the page may take over this gesture" — so the compositor can't scroll until the handler returns and says so. Passive-by-default exists to protect exactly this: most wheel listeners observe, they don't consume. The conflict is real: custom scroll-jacking genuinely needs non-passive — and pays the jank tax; the fix is to make the non-passive surface as small as possible (the exact container, not `window`/`document`), and to do the minimum work inside the handler.

## How we found it

The console intervention warning names the listener. In Performance, a scroll recording with non-passive handlers shows long tasks immediately following every scroll gesture (the main-thread wait). The passive test is one line: remove `preventDefault` temporarily — if jank disappears, the listener was blocking scroll.

## The fix

Scope and annotate deliberately:

```ts
container.addEventListener("wheel", onWheel, { passive: false }); // only on the timeline node
```

- Attach to the **specific container**, never to `window`/`document`/`body` unless truly page-global.
- Inside the handler: no layout reads (see the layout-thrashing article), no synchronous work; pan via `transform` on a rAF-throttled path.
- Pure observers (analytics, scroll-spy) should stay **passive by omission** — declare `{ passive: true }` to make the intent explicit and future-proof.
- Modern alternative for nested scroll areas: CSS `overscroll-behavior: contain` solves the "page scrolls when I scroll the panel" problem without JS at all.

---

## Takeaways (checklist)

1.  `wheel`/`touchmove` listeners on `window`/`document`/`body` are passive by default — `preventDefault` is ignored with a console warning.
2.  `{ passive: false }` restores preventDefault and costs scroll jank: the compositor waits for the handler.
3.  Keep the non-passive surface minimal: exact container, minimal handler work, rAF-throttled transforms.
4.  `overscroll-behavior: contain` replaces most "prevent page scroll inside panel" JS entirely.
5.  The `[Intervention] Unable to preventDefault` console warning is the diagnosis, not noise.


[⬅ Back to articles](../README.md)
