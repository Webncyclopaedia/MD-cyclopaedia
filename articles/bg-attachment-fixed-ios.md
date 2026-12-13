[⬅ Back to articles](../README.md)


# The parallax that froze on iPhone: `background-attachment: fixed`

> A real-world case: a Vite + React landing with a classic parallax hero: `background-attachment: fixed` on a full-height section. Desktop is gorgeous. On iPhone the background renders **zoomed into a single tile**, static, covering the whole section — the effect isn't degraded, it's broken. Safari on iPad is fine; Safari on iPhone is not.

## Symptom

On iOS Safari (and other mobile WebKit contexts), a `background-attachment: fixed` element shows its background as if it were scaled to the viewport size and pinned — a giant, static, wrongly-cropped image. No console errors. Android Chrome either ignores the attachment (scrolls it like `scroll`) or renders a compromise; the effect is "lost", not "broken" — which makes the iOS case look like a different bug.

## When it appears

```css
.hero {
  background-image: url("/hero.jpg");
  background-attachment: fixed;   /* ← iOS: tile-zoomed, static */
  background-size: cover;
}
```

Any decorative fixed-background section. The trigger is mobile Safari specifically; desktops and iPads render the intended effect.

## The mechanics of the bug

`background-attachment: fixed` positions the background relative to the **viewport**, not the element. Mobile Safari's viewport has no stable scroll position to anchor to (the toolbar-resize problem from the first articles of this series), and WebKit on iPhone implements fixed attachment by painting the background relative to the initial viewport *scaled to the layout viewport size* — hence the giant tile. It's a known WebKit limitation with a decade of open bugs; mobile Safari simply doesn't support the effect.

The `background-size: cover` interplay makes it worse: cover is computed against the element, but the attachment is against the viewport — the two systems produce the zoomed-crop look.

## How we found it

Open the page on a real iPhone (the simulator renders closer to desktop than a real device): the background is one huge static image. In responsive mode on desktop Safari with a touch UA the bug often doesn't reproduce — the device is the only honest test.

## The fix

Drop the attachment on touch/mobile and keep the effect where it works — or replace the mechanism entirely:

```css
.hero { background-attachment: fixed; }

@supports (-webkit-touch-callout: none) {
  /* iOS Safari */
  .hero { background-attachment: scroll; }
}
```

The sturdier approach that works everywhere: a `position: fixed` pseudo-element (or a real div) with `z-index: -1` behind the section — fixed-position backgrounds are a supported, smooth path on iOS (with the caveat that the fixed layer interacts with the toolbar; test the transition). JS-driven parallax (transform on scroll, rAF-throttled) is the third option, with the battery cost that implies.

---

## Takeaways (checklist)

1.  Mobile Safari does not support `background-attachment: fixed` — it renders a zoomed, static tile.
2.  The failure is iOS-specific and ugly (not a graceful degradation), which is why it reads as "a different bug".
3.  Test on a real iPhone; responsive-mode Safari often doesn't reproduce it.
4.  The portable replacement is a fixed-position layer behind the content, or JS-driven transform parallax.
5.  Decorative-only feature: gate it behind `@supports`/media queries rather than shipping a broken hero to a third of your audience.


[⬅ Back to articles](../README.md)
