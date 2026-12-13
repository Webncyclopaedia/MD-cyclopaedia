[⬅ Back to articles](../README.md)


# The dashboard that showed yesterday's data: heuristic HTTP caching

> A real-world case: a Vite + React dashboard fetching `/api/stats` with plain `fetch`. No `Cache-Control` header was set on the response, so browsers applied **heuristic caching**: since the resource had a `Last-Modified` and no freshness info, the browser decided it was fresh for 10% of its age — and served it from the disk cache for the rest of the day. Refresh didn't help (it revalidated only the document), and the "live" dashboard showed numbers up to hours old. Different users saw different staleness.

## Symptom

Data is stale for some users and some durations, changes after a hard reload (Ctrl+Shift+R), and the Network tab shows requests served from `(disk cache)` with no round trip. The API is fast and correct; the browser just doesn't ask it. The bug "moves" between users because staleness depends on the resource's age at first fetch.

## When it appears

```ts
fetch("/api/stats").then((r) => r.json()); // ← response has Last-Modified but no Cache-Control
```

Any frequently-changing API response served without explicit caching headers. The origin (nginx, a framework default, an object storage bucket) adds `Last-Modified`/`ETag` automatically, and that's enough for the heuristic to kick in.

## The mechanics of the bug

RFC 9111 lets a cache store a response with no explicit freshness and serve it without revalidation for a *heuristic* lifetime — the common calculation is `10% of (Date - Last-Modified)`. A file modified an hour ago is "fresh" for ~6 minutes; one modified yesterday, for ~2.4 hours. The browser is behaving correctly per spec: the origin simply didn't declare a policy, so the cache guessed.

Reload semantics add the confusion: a normal reload revalidates the *document*, and subresources are revalidated conditionally (`If-Modified-Since`) — but fetches from JS during normal navigation may come straight from the heuristic cache without any request at all.

## How we found it

DevTools → Network, tick "Disable cache" while DevTools is open — the data becomes fresh, which is the trap (the bug hides from developers). Turn it off and compare: the request row shows `(disk cache)` / "from cache" and no server timing. `curl -I` the endpoint: no `Cache-Control` in the response headers — the smoking gun.

## The fix

Declare the policy explicitly for dynamic API responses:

```http
Cache-Control: no-store
```

— when correctness beats performance, or, better:

```http
Cache-Control: no-cache        # store it, but revalidate every time (ETag round trip)
```

For genuinely cacheable data (thumbnails, versioned assets) keep long lifetimes with versioned URLs. The distinction lives at the API layer, one header at a time — and the default for a "live" endpoint should never be "unspecified".

---

## Takeaways (checklist)

1.  No `Cache-Control` ≠ no caching: browsers apply heuristic freshness (commonly 10% of age since `Last-Modified`).
2.  Staleness varies per user and grows with the resource's age — that's why the bug "moves".
3.  DevTools' "Disable cache" masks the bug while it's open; always test with it off.
4.  `no-store` for must-be-fresh, `no-cache` for store-but-revalidate (cheap with `ETag`), long lifetimes only for versioned assets.
5.  `(disk cache)` in the Network tab with zero server time on a "live" endpoint is the fingerprint.


[⬅ Back to articles](../README.md)
