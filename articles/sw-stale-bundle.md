[⬅ Back to articles](../README.md)


# The deploy that didn't happen: service worker serving last week's bundle

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | A subset of users keeps the old UI for days after a deploy; the "new version" toast is inconsistent; stuck clients sit on various old releases |
| **Environment** | Any PWA with a precaching service worker (Workbox or hand-rolled) using cache-first for `index.html` |
| **Root cause** | The old SW stays in control until every tab it controls closes (per spec); cache-first on the entry HTML keeps serving old markup referencing old hashed bundles |
| **Fix in one line** | `skipWaiting` + `clients.claim()` + one `controllerchange` reload; network-first for `index.html`; user-initiated update banner |

> **TL;DR:** A service worker update is a background download with its own lifecycle: the new worker installs but activates only when every tab controlled by the old worker closes — and a cache-first `index.html` keeps serving old markup referencing old bundles until then. Cure: `skipWaiting` + `clients.claim()` + a single `controllerchange` reload (ideally user-initiated), and network-first for the entry HTML. The client-version distribution in analytics is the only honest test of an update strategy.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: Vite + React PWA with Workbox precaching. A new version ships, the banner "update available" never shows for some users, and they keep working in the old UI — creating data in a schema the new API no longer accepts. The `index.html` on the server is new; the users are running code from two deploys ago. And some of them stay there for days.

</details>

## 🐛 Symptom

After a deploy, a subset of users keeps the old UI. A hard refresh sometimes helps, sometimes not. The "new version available" toast appears — or doesn't — inconsistently. Server logs show old API clients that never upgrade, each stuck on some earlier release, not necessarily the previous one.

## ⚙️ When it appears

```js
// sw.js — registered once, precaches everything
workbox.precaching.precacheAndRoute(self.__WB_MANIFEST);

self.addEventListener("fetch", (event) => {
  event.respondWith(caches.match(event.request)); // cache-first, forever
});
```

The service worker controls `index.html` and hashed assets. Cache-first means: as long as the *old* worker is installed, it keeps serving the *old* precache — including the old `index.html` that references the old hashed bundles.

## 💡 The mechanics of the bug

A service worker update is itself a background download with its own lifecycle: the browser checks the script byte-by-byte, installs the new worker, and activates it only when **every tab controlled by the old worker is closed** (unless you call `skipWaiting`). A user with three pinned tabs can hold the old worker alive indefinitely.

Three failure modes stack:

1.  **No `skipWaiting`** — the new worker waits for all tabs to close; "reload" only reloads the page under the old worker.
2.  **The page doesn't listen for `controllerchange`** — even after activation, the already-loaded tab keeps running old JS until a second reload.
3.  **Cache-first on `index.html`** — the HTML that would reference the new bundles is itself served from the old cache.

The map of the stuck update:

```text
deploy: new index.html + new hashed bundles on the server
    │
    ▼
browser fetches sw.js → new worker installs
    │
    ▼
"waiting to activate"                    ← old worker still controls the tab
    │
    ▼
user reloads → page loads UNDER THE OLD WORKER
    │
    ▼
cache-first index.html → old markup → old bundles
    │
    ▼
user keeps last week's UI                ← until every tab closes
```


> [!IMPORTANT]
> The update pipeline depends on an event ("user closes all tabs, then reloads") nobody designed and nobody can see.

## 🔬 How we found it

> [!TIP]
> In DevTools → Application → Service Workers: status "waiting to activate" for the new version, "skipWaiting" checkbox unticked. `navigator.serviceWorker.controller.scriptURL` still points at the old script. The Update tab shows the byte-diff the browser already fetched but cannot activate.

## 🩹 The fix

Shorten the chain deliberately:

```js
self.addEventListener("install", (event) => self.skipWaiting());
self.addEventListener("activate", (event) => event.waitUntil(clients.claim()));
```

```ts
navigator.serviceWorker.addEventListener("controllerchange", () => {
  window.location.reload(); // adopt the new controller exactly once
});
```

For `index.html`, prefer `networkFirst` (or `staleWhileRevalidate`) — hashed assets may stay cache-first because their names change with their content. And gate the reload so a mid-session refresh doesn't interrupt a form: listen for `controllerchange`, show the "Update ready — reload" banner, and let the user choose the moment.

---

## ✅ Takeaways (checklist)

1.  The old service worker stays in control until every tab it controls is closed — that's the spec, not a bug in Workbox.
2.  `skipWaiting` + `clients.claim()` + one `controllerchange` reload is the minimal correct update story.
3.  Never cache-first the entry HTML; hash-named assets yes, `index.html` no.
4.  "Update available" must be user-initiated when data is at stake: reloading under a user's fingers is worse than staleness.
5.  Monitor stuck versions in analytics — the distribution of client versions after a deploy is the only honest test of an update strategy.


[⬅ Back to articles](../README.md)
