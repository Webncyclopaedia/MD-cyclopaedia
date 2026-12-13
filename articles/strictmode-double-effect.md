[⬅ Back to articles](../README.md)


# Two subscriptions in dev: StrictMode double-invokes your effects

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | In `npm run dev`, sockets, analytics pings and API calls from effects happen twice; production is single |
| **Environment** | React 18+ with `StrictMode` in development: effects with subscriptions whose setup/cleanup don't mirror |
| **Root cause** | StrictMode intentionally mounts → unmounts → remounts every component in dev, running each effect twice to expose remount-unsafe code |
| **Fix in one line** | Make every setup/cleanup pair a perfect mirror (same references); keep StrictMode on as the leak detector |

> **TL;DR:** React 18's StrictMode intentionally mounts → unmounts → remounts every component in development, so each effect's setup runs twice — by design, to expose effects that can't survive a real remount (Suspense, routes, error retries). Doubling in dev means the setup/cleanup pair isn't mirrored, and that leak will surface in production on every actual remount. Cure: fix the pair (unsubscribe with the same reference, clear timers, revert counters) — never delete StrictMode.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: Vite + React 18 app. In development, every WebSocket connection and every analytics event arrives twice. Production is clean. Someone "fixed" it by removing `StrictMode` — and quietly deleted the guard that would have caught a real bug three months later.

</details>

## 🐛 Symptom

In `npm run dev`: two socket connections per tab, duplicate analytics pings, doubled API calls from effects, console logs printed in pairs. After `npm run build` + serve — everything single. Nothing throws; the app just does everything twice.

## ⚙️ When it appears

```tsx
useEffect(() => {
  const ws = new WebSocket(url);       // runs twice in dev
  ws.onmessage = (e) => apply(e.data);
  return () => ws.close();             // cleanup also runs, in between
}, [url]);
```

React 18's `StrictMode` intentionally mounts → unmounts → remounts every component in development, to surface effects that are not resilient to remounting. Every effect setup runs twice.

The map of the dev-only lifecycle:

```text
StrictMode mount (dev only)
    │
    ▼
effect setup #1     → open socket A, subscribe listeners
    │
    ▼
simulated unmount
    │
    ▼
effect cleanup #1   → close ??? ← if this undoes something else,
    │                              socket A lives on
    ▼
effect setup #2     → open socket B
    │
    ▼
result: A + B both active        ← "everything happens twice"
```

## 💡 The mechanics of the bug

> [!IMPORTANT]
> StrictMode is not a bug factory; it is a **simulator of a real lifecycle**. Components remount in production too — under `<Suspense>`, route transitions, error-boundary retries, or React's own offscreen/activation features. An effect that survives double-invocation in StrictMode will survive those as well.

The double subscription appears only when the effect *and* its cleanup disagree: cleanup closes a different socket than the one opened, listeners are added to a global object that cleanup doesn't touch, or the cleanup is missing entirely. StrictMode simply runs that broken pair twice, side by side, so the leak is visible immediately instead of in production.

> [!WARNING]
> The dangerous "fix" is deleting StrictMode: it hides the symptom and keeps the defect — the same code will leak on every real remount.

## 🔬 How we found it

Add a log pair:

```tsx
useEffect(() => {
  console.log("open", performance.now());
  return () => console.log("close", performance.now());
}, []);
```

In dev you will see `open → close → open`. If between the two `open`s the cleanup does not undo exactly what the setup did, the effect is not remount-safe — and that is the finding, not the double log.

## 🩹 The fix

Make every setup/cleanup pair a perfect mirror:

```tsx
useEffect(() => {
  const ws = new WebSocket(url);
  ws.onmessage = (e) => apply(e.data);

  return () => {
    ws.onmessage = null;
    ws.close();
  };
}, [url]);
```

Checklist per effect: every `addEventListener` has a matching `removeEventListener` with the same function reference; every timer has a `clear`; every module-level counter touched in setup is reverted in cleanup; subscriptions store what they subscribe to. Keep `StrictMode` on — it is the only tool that shows the leak before production does.

---

## ✅ Takeaways (checklist)

1.  StrictMode double-invokes effects in dev on purpose: it simulates a remount, not a glitch.
2.  A "works once StrictMode is removed" app is an app with a remount-unsafe effect — the leak will surface in production.
3.  Every effect must be a closed pair: what setup creates, cleanup destroys, by the same reference.
4.  Double socket/analytics/API events in dev are StrictMode working, not React breaking.
5.  Test remount-safety by keying the component (`<Comp key={n} />`) in dev — StrictMode already does it for you.


[⬅ Back to articles](../README.md)
