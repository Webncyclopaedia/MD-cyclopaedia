[⬅ Back to articles](../README.md)


# The search that answered the wrong question: stale responses overwriting newer ones

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | Search results sometimes correspond to a shorter prefix of the query, especially on slow networks; a retry fixes it |
| **Environment** | Any search-as-you-type UI with debounced requests; overlapping in-flight responses |
| **Root cause** | Debounce throttles requests but HTTP guarantees no response ordering — a setter that trusts arrival order paints whatever resolves last |
| **Fix in one line** | `AbortController` to cancel the request + an `alive` flag (or monotonic request id) checked at paint time |

> **TL;DR:** Debounce protects the server from a request per keystroke — it says nothing about response order. On a slow network an older query's response can arrive last, and a setter that trusts arrival order paints stale results with no error anywhere. Cure: cancel the outdated request with `AbortController` and, at paint time, verify the response is still current (`alive` flag or monotonic request id) — never compare anything at request time.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: Vite + React catalog with search-as-you-type, debounced at 300ms. A QA engineer types "notebook" fast and gets results for "note" — the request for the full word fired later, but its response arrived earlier than the response to an *older* query. The list flickers back to a narrower result set. No errors anywhere.

</details>

## 🐛 Symptom

The results sometimes correspond to a shorter prefix of what is typed — especially on slow connections. The newer request clearly left the client later, yet an older response paints last. Retrying by hand fixes it, so everyone blames "the network being flaky".

## ⚙️ When it appears

```ts
const [query, setQuery] = useState("");

useEffect(() => {
  const t = setTimeout(() => {
    fetch(`/api/search?q=${query}`)
      .then((r) => r.json())
      .then((data) => setResults(data)); // ← whoever arrives last wins
  }, 300);
  return () => clearTimeout(t);
}, [query]);
```

Debounce protects the *server* from a request per keystroke. It does nothing about the *order of responses*.

The map of the race:

```text
user types "note" → debounce 300ms
    │
    ▼
request #1 fires: GET /api/search?q=note        ← old question
    │
    ▼
user keeps typing "notebook" → debounce fires
    │
    ▼
request #2 fires: GET /api/search?q=notebook    ← new question
    │
    ▼
#2 answers first → results for "notebook" painted
    │
    ▼
#1 answers LAST → setResults("note" results)    ← stale overwrites fresh
    │
    ▼
the list shows results for a question nobody asked   ← the flicker
```

## 💡 The mechanics of the bug

HTTP has no ordering guarantee between concurrent requests: a request fired earlier can be routed slower, retried by an intermediary, or simply answered later. Two requests in flight means two futures racing, and `setResults` happily applies whichever resolves last.

> [!IMPORTANT]
> The bug needs three conditions, and any search box has all three: overlapping requests, network jitter, and a state setter that trusts arrival order. As traffic grows, the window widens — the "works on my machine" phase lasts exactly until the first latency spike.

## 🔬 How we found it

> [!TIP]
> In the Network tab, sort requests by "Waterfall" while typing: an older request (the `note` one) completes *after* the newer (`notebook`). In the console, log both the query and the payload length at `setResults` time — the mismatch is visible on the spot.

## 🩹 The fix

Make every response prove it is still current before it paints:

```ts
useEffect(() => {
  let alive = true;
  const controller = new AbortController();

  const t = setTimeout(() => {
    fetch(`/api/search?q=${query}`, { signal: controller.signal })
      .then((r) => r.json())
      .then((data) => { if (alive) setResults(data); });
  }, 300);

  return () => {
    alive = false;      // a late response from a dead effect is ignored
    controller.abort(); // and the request itself is cancelled
    clearTimeout(t);
  };
}, [query]);
```

The `alive` flag is the essential part: `abort()` prevents the fetch, but a response already in flight can still resolve. Compare `alive` *at paint time*, not at request time. Alternatively keep a monotonically increasing `requestId` and drop responses whose id is not the newest.

---

## ✅ Takeaways (checklist)

1.  Debounce throttles requests; it does not order responses. Any racing setter needs a staleness guard.
2.  `AbortController` cancels the request; the `alive` flag cancels the *render*. Use both.
3.  A monotonic request id works in any framework: the newest id is the only one allowed to paint.
4.  Test with an artificially slowed endpoint (200ms, 2s) — ordering bugs are invisible on fast networks.
5.  The same race applies to tabs, wizards and multi-step forms: any "last response wins" state is a bug waiting for latency.


[⬅ Back to articles](../README.md)
