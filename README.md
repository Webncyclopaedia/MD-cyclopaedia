# 📚 Markdown encyclopaedia

**A Markdown knowledge base about web development: real bugs, the mechanics behind them, and fixes you can paste.**

Everything here comes from shipped front-end work - SPA landing pages, Vite + React projects, CSS layout in production. No link dumps, no "10 best frameworks" lists: each entry starts with a real symptom, explains **why** the browser behaves that way, and ends with working code.

## 📂 Articles

|  #  | Article                                                                                                                                | What it fixes                                                                                 |
| :-: | :------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------- |
|  1  | 🦊 [Firefox on iPhone: content jitters along with the toolbar](./articles/scroll-firefox-ios-toolbar.md)                               | Hero content jumps in sync with the toolbar hide/show animation                               |
|  2  | 🧭 [iOS Safari freezes on the first screen: scrolling is dead](./articles/scroll-safari-freeze.md)                                     | Document scroll locked by a root-level `overflow-x: hidden` + `height: 100%`                  |
|  3  | 📱 [Icons that iPhone "eats": iOS WebKit and inline SVG percentages](./articles/svg-icons-ios.md)                                      | Inline SVG squashed and clipped inside a round flex button                                    |
|  4  | 🧱 [The flex item that refuses to shrink: `min-width: auto`](./articles/flex-item-min-width-auto.md)                                   | Horizontal page scroll on mobile caused by a flex item that can't shrink                      |
|  5  | 🔍 [iOS Safari zooms the page when you tap an input](./articles/ios-input-autozoom.md)                                                 | Form controls under 16px trigger auto-zoom, shifting fixed UI off-screen                      |
|  6  | 🥞 [`z-index: 9999` and still underneath: the stacking context nobody declared](./articles/z-index-stacking-context.md)                | Overlays trapped by an ancestor `transform`/`filter`/`opacity`                                |
|  7  | 🗄️ [IndexedDB finished my transaction while I was `await`ing](./articles/indexeddb-transaction-inactive.md)                            | `TransactionInactiveError` from awaiting inside an auto-committing transaction                |
|  8  | 🪙 [The cent that never came back: `Math.round` is not symmetric](./articles/money-rounding-negative-ledger.md)                        | One-directional ledger drift caused by rounding negative refund amounts                       |
|  9  | 🌍 [€1.234,56 became €1,23: `parseFloat` and the locale](./articles/locale-money-input-parsefloat.md)                                  | Locale-formatted money parsed back with `parseFloat` → 1000× too small                        |
| 10  | 📉 [The chart froze while the socket stayed OPEN](./articles/websocket-frozen-chart-half-open.md)                                      | Half-open WebSocket with no heartbeat, so the feed dies silently                              |
| 11  | 📋 [The virtualized table that rendered nothing](./articles/react-virtualized-blank-table.md)                                          | `AutoSizer` measuring `0` height and `CellMeasurerCache` keyed by index                       |
| 12  | 📅 [The booking that jumped a day back: `new Date("2026-03-01")` is not the date you think](./articles/date-iso-utc-off-by-one-day.md) | Date-only strings parsed as UTC midnight: the day slides back on display west of UTC and on save east of it |
| 13  | ⚖️ ["1,299" became €1.30: one separator, no locale](./articles/price-separator-ambiguity.md)                                           | A separator heuristic silently divides whole-euro prices by 1000                              |
| 14  | 🔢 [The order that belonged to someone else: `JSON.parse` and integers above 2^53](./articles/json-bigint-id-precision-loss.md)        | 64-bit IDs sent as JSON numbers: `JSON.parse` rounds two orders into one key                 |
| 15  | 🔢 [Chrome on Android: input focus breaks sticky footer positioning](./articles/input-focus-breaks-sticky-footer.md)        | the virtual keyboard slides up, and the sticky footer button "jumps" directly on top of the keyboard                 |
| 16  | 🪟 [The modal that scrolled away: `position: fixed` inside a transformed ancestor](./articles/fixed-inside-transformed-parent.md) | A hover `transform` on a card becomes the containing block for the `fixed` modal inside it |
| 17  | 🖱️ [The menu that stays open: stuck `:hover` on touch screens](./articles/stuck-hover-touch.md)                             | Touch devices pin `:hover` on tap, so a hover-only dropdown never closes |
| 18  | 🏁 [The search that answered the wrong question: stale responses overwriting newer ones](./articles/search-race-stale-response.md) | Racing `fetch` responses arrive out of order and an older result paints last |
| 19  | 👯 [Two subscriptions in dev: StrictMode double-invokes your effects](./articles/strictmode-double-effect.md)                | React 18 StrictMode double-mounts effects in dev, exposing non-remount-safe subscriptions |
| 20  | 🔤 [10 sorts before 2: the default sort is alphabetical](./articles/sort-lexicographic.md)                                   | `sort()` without a comparator or with `NaN` from a string comparator permutes rows arbitrarily |
| 21  | 📦 [The deploy that didn't happen: service worker serving last week's bundle](./articles/sw-stale-bundle.md)                 | Cache-first SW keeps every controlled tab on the old bundle until all tabs close |
| 22  | ⌨️ [The form that submitted half a word: IME composition and the Enter key](./articles/ime-composition-enter.md)             | Enter during IME composition sends half-finished messages for CJK users |
| 23  | ⏲️ [The poller that missed its minute: throttled timers in background tabs](./articles/background-tab-timer-drift.md)        | Hidden tabs throttle `setInterval` to minutes, drift and burst on return |
| 24  | 🎬 [The video that never started: autoplay on iOS needs `muted` and `playsinline`](./articles/ios-video-autoplay.md)         | iOS refuses unmuted, non-inline, programmatic autoplay — and Low Power Mode kills it entirely |
| 25  | 🧷 [The page that yanked itself up: scroll anchoring](./articles/scroll-anchoring-jump.md)                                   | Unsized media above the viewport makes scroll anchoring over-correct and the page jump |
| 26  | 🧰 [The toolbar that grew margins: flex `gap` in old Safari](./articles/flex-gap-old-safari.md)                              | `gap` in flexbox is ignored by Safari < 14.1 while grid `gap` works on the same page |
| 27  | 🫥 [The basket that vanished: `localStorage` in Safari private mode](./articles/safari-private-localstorage.md)              | Private mode throws `QuotaExceededError` on the first `setItem`, killing the rest of the handler |
| 28  | ⏰ [The reminder that fired an hour late: DST and "tomorrow"](./articles/dst-off-by-one-hour.md)                            | "Tomorrow at 9" as clock math (`+24h`) shifts an hour across a DST boundary |
| 29  | 📄 [The PDF that opened instead of downloading: the `download` attribute and cross-origin blobs](./articles/download-attribute-crossorigin.md) | Cross-origin `download` is a hint only — `Content-Disposition: attachment` decides |
| 30  | 🔙 [The tab that came back from the dead: bfcache and stale pages](./articles/bfcache-stale-page.md)                         | Back/Forward restores the page from memory with zero network requests, stale state included |
| 31  | 🧲 [The header that never stuck: `position: sticky` inside an `overflow: hidden` ancestor](./articles/sticky-inside-overflow-hidden.md) | An overflow ancestor hijacks the sticky context; `overflow: clip` is the cure |
| 32  | ⌨️ [The focused input that hid under the keyboard: iOS and the scroll that never happened](./articles/ios-focus-under-keyboard.md) | iOS keyboard is an overlay; inner-scroll containers defeat Safari's focus reveal |
| 33  | 🔢 [The steps that reordered themselves: integer-like keys sort first in JS objects](./articles/object-numeric-keys-order.md) | Object key order is specified: numeric-like keys hoist ascending before insertion-ordered strings |
| 34  | 💳 [The order that was charged twice: a submit button inside a form](./articles/double-submit-form-button.md)                | `<button>` in a form is `type="submit"` — click handler and native submission both fire |
| 35  | 📅 [The date field that lied about its format: `<input type="date">` value is always ISO](./articles/date-input-value-format.md) | Display format is locale-based, `.value` is always `YYYY-MM-DD` — and empty is `""` |
| 36  | 🩻 [The accordion that lagged: layout thrashing from read-write loops](./articles/layout-thrashing-accordion.md)             | Interleaved layout reads and writes force synchronous reflow per loop iteration |
| 37  | 👻 [The field that vanished from the payload: `JSON.stringify` and `undefined`](./articles/json-undefined-field-drop.md)      | `undefined` values are omitted on the wire — "clear the field" becomes "no change" |
| 38  | 🙃 [The filter that never filtered: the string `"false"` is truthy](./articles/string-false-truthy.md)                        | Query params, attributes and storage reads are strings; `"false"` is truthy |
| 39  | 🧭 [The list that opened mid-page: SPA navigation and scroll restoration](./articles/pushstate-scroll-restoration.md)        | Browser restoration, router scrollTo and async content fight over one scroll position |
| 40  | ♾️ [The infinite scroll that stopped two screens early: IntersectionObserver and the root](./articles/intersection-observer-root.md) | The default root is the viewport; inner-scroll containers need `root` and `rootMargin` |
| 41  | 📋 [The copy button that worked only over HTTPS: Clipboard API permissions](./articles/clipboard-https-gesture.md)            | Clipboard API needs a secure context and a live user gesture; `execCommand` is the fallback |
| 42  | 🎨 [The row that kept someone else's state: React keys from array index](./articles/react-key-index-state.md)                 | Index keys are slot identity — uncontrolled state migrates when items move |
| 43  | 📏 [The layout that was always 15px too wide: `100vw` includes the scrollbar](./articles/vw-scrollbar-width.md)               | `100vw` counts the scrollbar, `100%` doesn't — the overflow is self-sustaining |
| 44  | 🔤 [The headline that jumped when the font arrived: FOUT and layout shift](./articles/font-swap-layout-shift.md)              | The webfont swap re-measures painted text; metric-compatible fallbacks make it invisible |
| 45  | 🍪 [The embed that logged everyone out: third-party cookies and SameSite](./articles/third-party-cookie-samesite-embed.md)    | SameSite defaults to Lax — cross-site iframe requests carry no session cookie |
| 46  | 🔁 [The loop that didn't wait: `forEach` + `async`](./articles/loop-await-foreach.md)                                          | `forEach` discards the callback's promise — "done" fires before anything completes |
| 47  | 🪟 [The window that never opened: popup blockers and async popups](./articles/window-open-popup-blocker.md)                   | `window.open` after an `await` voids the user activation — open first, fill later |
| 48  | 🪞 [The state that changed by reference: nested objects and immutability](./articles/shallow-copy-mutation.md)                | Shallow spread copies references; mutating nested objects corrupts the previous state |
| 49  | 📎 [The upload that ignored the second attempt: file input and its value](./articles/file-input-second-attempt.md)            | Re-selecting the identical file fires no `change` — clear the input after consuming |
| 50  | 🔓 [The tab that owned the opener: `target="_blank"` without `rel="noopener"`](./articles/target-blank-opener.md)             | The new page gets a live `window.opener` and can navigate your tab (reverse tabnabbing) |
| 51  | 🕰️ [The dashboard that showed yesterday's data: heuristic HTTP caching](./articles/http-heuristic-caching.md)                 | No `Cache-Control` ≠ no caching: browsers guess freshness from `Last-Modified` |
| 52  | 🍞 [The toast that snapped back: missing `animation-fill-mode`](./articles/animation-fill-mode-snap.md)                       | Keyframes apply only while running — the end state must live in base styles too |
| 53  | 🚫 [The field that disappeared from the form: `disabled` vs `readonly`](./articles/disabled-readonly-field.md)                | Disabled inputs are excluded from submission; readonly are sent but not editable |
| 54  | 🔗 [The query that broke on the ampersand: missing `encodeURIComponent`](./articles/encodeuri-query-params.md)                | `&`, `#`, `+`, `%` in a value change the URL's structure — build queries with `URLSearchParams` |
| 55  | 🖼️ [The parallax that froze on iPhone: `background-attachment: fixed`](./articles/bg-attachment-fixed-ios.md)                 | Mobile Safari renders fixed backgrounds as a zoomed static tile |
| 56  | 🕳️ [The gap that disappeared: margin collapse](./articles/margin-collapse-gap.md)                                            | Vertical margins of siblings/parent-child merge — flex `gap` sidesteps the whole class |
| 57  | 🎈 [The preview that ate memory: blob URLs never revoked](./articles/blob-url-memory-leak.md)                                 | Every `createObjectURL` holds its bytes until `revokeObjectURL` or document death |
| 58  | 🎯 [The tab order that jumped: positive `tabindex`](./articles/positive-tabindex-order.md)                                    | Positive tabindex moves the subtree to the front of the tab sequence — always a bug |
| 59  | ⚡ [The animation that played instantly: transitioning `display`](./articles/transition-display-instant.md)                    | `display: none` has no "before" state — use visibility, two-frame classes or `@starting-style` |
| 60  | 🛞 [The custom scroll that broke the page: passive wheel listeners](./articles/passive-wheel-listener.md)                     | Wheel listeners on window/document are passive by default; non-passive costs scroll jank |



## 💡 Navigation tip

Every article opens **and** ends with the **`⬅ Back to articles`** link. Use it to return to this list instantly, without the browser's back button.

## 🤝 Contributing

1. Copy the structure of an existing article: back link at the top, `# Title`, a case blockquote, sections, `---`, and a `## Takeaways (checklist)`.
2. Keep it web-dev focused: a reproducible front-end symptom, the mechanics behind it, and a fix.
3. Write in English, use fenced code blocks with an explicit language tag (`css`, `tsx`, `js`, `bash`), and translate code comments too.
4. Add the new entry to the table above.

_Feel free to contribute._
