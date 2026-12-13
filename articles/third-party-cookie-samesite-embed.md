[⬅ Back to articles](../README.md)


# The embed that logged everyone out: third-party cookies and SameSite

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | Auth works on the standalone domain but fails inside cross-site iframes: API calls go out without the session cookie → 401 → login loop |
| **Environment** | A session cookie consumed inside a cross-site `<iframe>` (embeds, widgets, payment frames, editors) |
| **Root cause** | Cookies without `SameSite` default to `Lax` — cross-site subresource requests carry no cookie; Safari/Brave block or partition harder |
| **Fix in one line** | `SameSite=None; Secure` (the pair is mandatory) + `Partitioned` (CHIPS) for durability under third-party blocking; plan a first-party fallback |

> **TL;DR:** Cookies without `SameSite` default to `Lax`: they travel with top-level navigations but **not** with cross-site subresource requests — which is exactly what an embedded app's API calls are. The session cookie never leaves the iframe, the API answers 401, and the embed loops on the login page. Cure: `SameSite=None; Secure` (the pair is mandatory — `None` without `Secure` is rejected outright), `Partitioned` (CHIPS) to survive third-party-cookie blocking, and a fallback plan for environments that block all third-party storage.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: a SaaS dashboard embedded as an `<iframe>` inside customers' portals. One Monday, every embedded session broke at once: users could log in directly on the SaaS domain, but inside the iframe the auth cookie was simply never sent. The deploy was on the SaaS side; the cookie line changed by one attribute.

</details>

## 🐛 Symptom

Authentication works on the service's own domain and fails inside the iframe: requests go out without the session cookie, the API answers 401, the embed shows the login page in a loop. Console warnings appear: "Cookie … will be soon blocked because it has the SameSite attribute … or a third-party context". Some browsers (Safari, Brave) fail harder and earlier than Chrome.

## ⚙️ When it appears

```http
Set-Cookie: session=abc123; Secure; HttpOnly
/* no SameSite → browsers default to Lax, which blocks cross-site sends */
```

…on a cookie consumed inside a cross-site `<iframe>` (embeds, widgets, payment frames, editors). Also hit by "third-party cookie phase-out" switches in browsers and by users with "block third-party cookies" enabled.

## 💡 The mechanics of the bug

> [!IMPORTANT]
> `SameSite` governs whether a cookie travels with cross-site requests. Chrome's default (since 2020) is `Lax`: cookies are sent for top-level navigations but **not** for subresource requests from a cross-site frame. An embedded app's API calls are exactly that — cross-site subresources — so the session cookie never leaves the iframe. Safari's ITP and Firefox's ETP go further and partition or block third-party storage outright.

The map of the withheld cookie:

```text
SaaS app embedded in a customer's portal (cross-site iframe)
    │
    ▼
API call from the iframe carries… no Cookie header
    │
    ▼
why: the session cookie was set without SameSite
    │
    ▼
browser default: SameSite=Lax
    │
    ▼
Lax sends cookies on top-level navigations only
    │
    ▼
cross-site subresource → cookie withheld → 401 → login loop   ← the report
```

`SameSite=None; Secure` opts the cookie back in for embedding — with two hard requirements: the `Secure` flag (HTTPS only) and a browser still willing to store third-party cookies at all.

## 🔬 How we found it

DevTools → Application → Cookies: select the frame's context; the cookie row warns "This Set-Cookie was blocked due to its SameSite attribute" (or shows the partition key). The Network tab on an embed request shows `Cookie:` absent while the same request on the standalone domain carries it.

## 🩹 The fix

```http
Set-Cookie: session=abc123; Secure; HttpOnly; SameSite=None; Partitioned
```

- `SameSite=None; Secure` for cookies that must cross sites — and nothing else: `None` without `Secure` is rejected outright.

> [!WARNING]
> `SameSite=None` without `Secure` is rejected by the browser outright — the cookie is dropped entirely, not downgraded.
- `Partitioned` (CHIPS) keeps the cookie working under third-party cookie blocking, scoped per top-level site — the durable answer for embeds.
- Server-side: verify the embed's `Sec-Fetch-Site: cross-site` path is allowed by CSRF checks that assumed same-site.
- Plan the fallback: for environments that block all third-party storage, token-in-URL handoff or a first-party proxy are the remaining options.

---

## ✅ Takeaways (checklist)

1.  Cookies without `SameSite` default to `Lax` — cross-site iframe requests carry no session cookie.
2.  `SameSite=None` requires `Secure`; without it the cookie is dropped entirely.
3.  `Partitioned` (CHIPS) survives third-party-cookie blocking by scoping per top-level site.
4.  Safari/Brave block harder than Chrome — test the embed in more than one engine.
5.  "Works standalone, fails embedded" is the signature; check the Network tab for the missing `Cookie` header.


[⬅ Back to articles](../README.md)
