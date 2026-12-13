[⬅ Back to articles](../README.md)


# The poller that missed its minute: throttled timers in background tabs

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | A `setInterval` poller fires minutes apart in hidden tabs, with drift and a burst of queued calls on return |
| **Environment** | Any timer-based poll/heartbeat/countdown; Chrome/Firefox/Safari all throttle hidden tabs (intensive throttling ≈ 1/min) |
| **Root cause** | Browsers budget timers per page for battery life — a timer is not a clock, and a hidden tab's schedule is approximate at best |
| **Fix in one line** | Schedule from a wall-clock grid, compute elapsed time from timestamps, slow down on `visibilityState === "hidden"` and catch up server-side |

> **TL;DR:** Browsers budget timers per page for battery life: a hidden tab's 30s `setInterval` degrades to once per minute, drifts, and bursts on return — a timer is not a clock. Cure: anchor the next tick to a wall-clock grid (`next = Date.now() + interval`), derive elapsed time from timestamps never from tick counts, pause or slow down when `document.visibilityState === "hidden"`, and let the server fill the gap with `since`.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: a React dashboard with a 30-second `setInterval` polling live prices. A customer leaves the tab open overnight; in the morning the chart shows a staircase of gaps — the poller fired every ~5 minutes, sometimes not for 20 minutes, while the tab sat in a background window. The server, meanwhile, logged a *burst* of requests exactly when the user came back.

</details>

## 🐛 Symptom

Timers fire far less often than scheduled when the tab is not visible: a 30s interval degrades to 60s, then to once per minute, and under battery pressure to once every several minutes. On return, several queued callbacks execute in a burst. On some machines `Date.now()` inside the callback shows minutes of drift.

## ⚙️ When it appears

```js
setInterval(() => {
  fetch("/api/prices").then(apply); // ← depends on the tab being visible
}, 30_000);
```

The map of an overnight session:

```text
tab in the foreground: polls every 30s        ██████
    │
    ▼
user switches away → throttling kicks in
    │
    ▼
hidden: interval fires ~1/min                 █░░█░░░█░░░░░░░░░░█
    then intensive: ~1 per several minutes    █░░░░░░░░░░░░░░░░░░░░░█
    │
    ▼
each late fire reschedules the next           ← drift accumulates
    │
    ▼
user returns → queued callbacks fire back-to-back
    │
    ▼
server sees a request burst                   ← the spike in logs
```

Any `setTimeout`/`setInterval`-based heartbeat, countdown, or poll — plus "silent notification" features. Chrome, Firefox and Safari all throttle; the details differ, the direction doesn't.

## 💡 The mechanics of the bug

Browsers budget timer execution per page: hidden tabs get their timers aligned to whole seconds (Chrome), then to once per minute after a few minutes (Chrome's "intensive throttling"), and Safari goes further under Low Power Mode. The intent is battery life; the effect is that a timer is no longer a clock.
> [!IMPORTANT]
> Three corollaries bite production code: drift (each late fire reschedules relative to the late fire, so errors accumulate), burst (several elapsed callbacks execute back-to-back when the page becomes visible, hammering the server), and silence (a 5s heartbeat in a hidden tab simply never runs on schedule).

## 🔬 How we found it

```js
setInterval(() => console.log(Date.now()), 30_000);
// hide the tab, come back in an hour:
// timestamps are minutes apart, then a burst on return
document.visibilityState; // "hidden" during the gaps
```

Cross-check with the server: request timestamps cluster around page-focus moments.

## 🩹 The fix

Anchor to wall time, not to the timer:

```js
async function poll() {
  const next = Date.now() + 30_000; // fixed grid, no accumulation
  try { apply(await fetch("/api/prices").then((r) => r.json())); }
  finally { setTimeout(poll, Math.max(0, next - Date.now())); }
}
```

Decisions to make explicitly:

- **`document.visibilityState`** — when hidden, poll less (or use server push instead of polling); resume instantly on `visibilitychange`.
- **Server-side catch-up** — send `since` and let the server fill the gap, instead of assuming the client polled every 30s.
- **For deadlines that must survive backgrounding** (reminders, booking expiry), compute from timestamps at render time, never from interval counts.

---

## ✅ Takeaways (checklist)

1.  Background tabs throttle timers by design: minutes between fires, bursts on return, drift everywhere.
2.  Never derive elapsed time from "how many times did the interval run" — store timestamps and compute.
3.  Schedule the next tick from a fixed wall-clock grid to stop error accumulation.
4.  Slow down or pause polling when `visibilityState === "hidden"`; catch the gap up server-side.
5.  A heartbeat/watchdog that must run in hidden tabs needs a different mechanism — timers alone will betray it.
6.  Test "leave the tab for an hour" on a real laptop on battery; dev machines in the foreground never reproduce this.


[⬅ Back to articles](../README.md)
