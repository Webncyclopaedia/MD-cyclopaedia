[⬅ Back to articles](../README.md)


# The tab that came back from the dead: bfcache and stale pages

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | Back/Forward instantly restores a page with old form data and state, zero network requests; "Back after logout" shows the logged-in page for a second |
| **Environment** | Any SPA/MPA relying on fresh data at resume time; the restore is invisible in the Network tab (nothing was fetched) |
| **Root cause** | The back/forward cache freezes the DOM and JS heap and resumes without load events — only `pageshow` with `event.persisted === true` fires |
| **Fix in one line** | Refetch critical state on `pageshow` with `persisted: true`; invalidate destructive flows via `location.replace` or storage events — don't disable bfcache globally |

> **TL;DR:** Browsers freeze fully loaded pages in memory for Back/Forward and resume them without any network request — no `load`, no refetch, only `pageshow` with `event.persisted === true`. A page whose correctness depends on fresh server data shows stale state after restore, and the Network tab proves nothing (nothing was fetched). Cure: revalidate critical state on the persisted `pageshow`, invalidate destructive flows (logout, delete) explicitly, and never tax every user with `no-store`/unload handlers to fix one edge.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: a React settings page. The user edits their email, hits Save, presses Back to the list, then Forward to return — and the settings page shows the **old email**. Sometimes pressing Back after logging out shows the logged-in dashboard for a second. Everyone blames caching headers; the cache headers are fine.

</details>

## 🐛 Symptom

Navigating back (or forward) instantly restores a full page — including scroll position, form contents and component state — without a network request. The restored page can be stale by one action: edits made before leaving are invisible after returning. The Network tab shows **no request at all** on Back/Forward, so "check what the server returned" leads nowhere — the server was never asked.

## ⚙️ When it appears

Any form + Back/Forward navigation flow. Most visible after destructive actions (logout, delete, checkout completion) where going Back resurrects a page that should be gone. The Network tab silence is the fingerprint: `pageshow` with `event.persisted === true` means the page came from the **back/forward cache (bfcache)**, not the network.

## 💡 The mechanics of the bug

Browsers freeze a fully loaded page in memory when you navigate away, so Back/Forward restores it in milliseconds. JavaScript execution pauses, but DOM and JS heap survive intact. On restore, no `load` event, no `DOMContentLoaded` — the page simply resumes; only `pageshow` (with `persisted: true`) fires.

The map of the resurrection:

```text
user is on the settings page, edits email
    │
    ▼
navigates away → browser FREEZES the page into memory
    │                                  (DOM, JS heap, scroll, form state)
    ▼
user saves the email, comes back via Back/Forward
    │
    ▼
page RESUMES from memory: no load event, no fetch
    │
    ├─ only signal: pageshow { persisted: true }
    │
    ▼
UI shows the pre-save state            ← "the old email"
```

The cache is intentionally aggressive, and it works *for* users — instant back-navigation is a feature. It betrays the app when the page's correctness depends on fresh server data at resume time: bfcache has no idea the email changed, the session ended, or the order was cancelled.

Certain things opt pages **out** of bfcache (unloading fetches, `Cache-Control: no-store` on the main document in some engines, WebSocket misuse, `beforeunload` handlers), which is why some pages *do* refetch and their developers "never see the bug".

> [!WARNING]
> Disabling bfcache (`no-store`, unload handlers) is the nuclear option — it taxes every back-navigation of every user to fix one edge. Prefer revalidating on restore.

## 🔬 How we found it

```js
window.addEventListener("pageshow", (e) => console.log("pageshow", e.persisted));
// navigate away, press Back → "pageshow true" — restored from bfcache
```

Network tab during Back: zero requests. The page resumed; nothing was fetched.

## 🩹 The fix

Re-sync on restore, not on load:

```js
window.addEventListener("pageshow", (event) => {
  if (event.persisted) refetchCriticalState(); // email, session, permissions
});
```

For state that must invalidate the cached page (logout), either show a fresh page after the action (`location.replace` breaks the back chain) or subscribe to the storage/session event the logout writes:

```js
window.addEventListener("storage", (e) => {
  if (e.key === "session") window.location.reload();
});
```

Fix the page *state* rather than fighting the cache: derive critical UI from data you can revalidate on `pageshow`. Disabling bfcache (`no-store`, unload handlers) is the nuclear option — it taxes every back-navigation of every user to fix one edge.

---

## ✅ Takeaways (checklist)

1.  Back/Forward can restore the page from memory with zero network requests — bfcache, by design.
2.  The only signal of a restore is `pageshow` with `event.persisted === true`; hook it to revalidate critical state.
3.  "Stale after Back" is not a caching-header bug when the Network tab is empty — nothing was cached, the page was frozen.
4.  Destructive flows (logout, delete) need explicit invalidation: `location.replace`, storage events, or refetch-on-restore.
5.  Don't break bfcache to fix staleness (`no-store` everywhere, unload handlers) — you tax every user to solve one case.
6.  Test with keyboard Back/Forward and browser history, not only in-app navigation links.


[⬅ Back to articles](../README.md)
