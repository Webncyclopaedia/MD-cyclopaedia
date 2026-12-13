[⬅ Back to articles](../README.md)


# The video that never started: autoplay on iOS needs `muted` and `playsinline`

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | A hero `<video autoplay>` plays on desktop/Android but stays on the poster frame on iPhone; `play()` rejects with `NotAllowedError` |
| **Environment** | iOS Safari (and WKWebView apps): programmatic or attribute autoplay of inline video |
| **Root cause** | iOS policy: autoplay is allowed only for `muted` videos with the `playsinline` attribute — and Low Power Mode disables autoplay entirely |
| **Fix in one line** | Put `muted` and `playsinline` as attributes on the element; catch the rejected `play()` and show a real play affordance |

> **TL;DR:** iOS will not start inline playback with sound without a user gesture: autoplay requires the `muted` content attribute and inline requires `playsinline` — and Low Power Mode disables autoplay entirely, even muted. Cure: set both attributes on the element (setting `video.muted = true` from JS after load is too late), catch the rejected `play()` promise (`NotAllowedError`) and render a real tap-to-play fallback.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: a Vite + React landing page with a hero loop video — `<video autoplay>`. On desktop and Android it plays silently and beautifully. On iPhone it shows the first frame and stops. Adding `autoplay` again, "fixing" React props, preloading — nothing. The video only starts after the user taps the big custom play button that was supposed to be decorative.

</details>

## 🐛 Symptom

`<video autoplay>` does not play on iOS Safari (and WKWebView apps): poster frame visible, `video.paused === true`, no error. Calling `play()` from `useEffect` returns a rejected promise: `NotAllowedError: The request is not allowed by the user agent or the platform…`. On desktop the same markup autoplays fine.

## ⚙️ When it appears

```tsx
<video src="/hero.mp4" autoPlay /> {/* plays everywhere except iPhone */}
```

Any video meant to start without a user gesture on iOS: hero loops, animated explainers, carousel slides with video. The video element may also be re-created on route change — the rejection repeats for each mount.

The map of the autoplay decision on iOS:

```text
page loads, <video autoplay> mounts
    │
    ▼
iOS checks the request
    │
    ├── muted attribute present?
    │     └─ no → autoplay refused     ← the default <video autoplay>
    │
    ├── playsinline attribute present?
    │     └─ no → inline playback refused (wants fullscreen, needs a gesture)
    │
    └── Low Power Mode on?
          └─ yes → autoplay refused entirely, even muted
    │
    ▼
play() rejects: NotAllowedError       ← poster frame frozen
    │
    ▼
fallback: tap-to-play affordance      ← the cure
```

## 💡 The mechanics of the bug

iOS will not start media playback with sound without a user gesture — a deliberate policy against surprise audio and battery burn (and against cellular data waste). The rules, in practice:

1.  **Autoplay is allowed only if the element is `muted`** (the `muted` *content attribute* on the element, not just `video.muted = true` set later — setting the property after load is too late in some iOS versions).
2.  **Inline playback requires `playsinline`** — otherwise iOS wants to take over the whole screen, which it will not do without a gesture, so it won't even try: the video may render as a black box or refuse inline playback entirely.
3.  **Low Power Mode disables autoplay entirely** — even muted. `play()` must be user-initiated; programmatic play rejects.

So the browser is not "broken": the markup asked for the one combination iOS refuses — unmuted, inline, programmatic start.

## 🔬 How we found it

```js
video.play().catch((e) => console.log(e.name, e.message));
// NotAllowedError …  ← on iOS, no gesture
video.muted;   // false  ← the smoking gun
video.playsInline; // false in Safari (the property mirrors the attribute)
```

> [!TIP]
> Test in Low Power Mode (Settings → Battery) — autoplay vanishes even for correct markup; that's the case that convinces stakeholders the fallback is needed.

## 🩹 The fix

```tsx
<video
  src="/hero.mp4"
  autoPlay
  muted
  playsInline
  loop
  preload="auto"
/>
```

For cases that genuinely need sound, start from a gesture:

```tsx
<button onClick={() => ref.current!.play()}>Watch with sound</button>
```

And treat the rejected promise as a signal, not an accident: catch `NotAllowedError` and show the poster/play UI instead of a frozen video.

---

## ✅ Takeaways (checklist)

1.  iOS autoplays only **muted** videos, inline only with **`playsinline`** — both as attributes on the element.
2.  Setting `video.muted = true` from JS after load is not equivalent to the `muted` attribute on iOS.
3.  Low Power Mode disables autoplay entirely — the app needs a tap-to-play fallback regardless.
4.  `video.play()` returns a promise: catch `NotAllowedError` and render a real play affordance.
5.  The rejection arrives per mount — routes and carousels re-create the element, so handle it per instance.
6.  "Works on desktop and Android" proves nothing about iOS media policy; test on the phone.


[⬅ Back to articles](../README.md)
