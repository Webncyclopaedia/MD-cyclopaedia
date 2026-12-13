[⬅ Back to articles](../README.md)


# The query that broke on the ampersand: missing `encodeURIComponent`

> A real-world case: a Vite + React search integration. A query was built as `` `/api/search?q=${term}` `` — and worked for every word a developer typed. Then a user searched for `tom & jerry`, and the request became `/api/search?q=tom & jerry`: the `&` split the query, `q` became `tom ` and a mystery parameter `jerry` appeared (value-less). Half the results, no error. A `#` in the query truncated everything after it.

## Symptom

Queries containing reserved URL characters (`&`, `+`, `#`, `?`, `%`, spaces, `/`) silently change meaning: parameters split, values truncate, `+` decodes to a space, `%` triggers malformed-URI errors downstream. Some terms work fine, which is why the bug survives demos and fixtures.

## When it appears

```ts
fetch(`/api/search?q=${term}`);                       // ← raw interpolation
fetch(`/api/search?q=${encodeURIComponent(term)}`);   // ← the fix
```

Any manual URL construction with user or API-provided strings: search terms, tags (`c++`), emails, file names with spaces.

## The mechanics of the bug

The URL query string has a grammar: `&` separates pairs, `=` separates key and value, `#` starts the fragment, `+` is a legacy space, `%XX` is the escape syntax. A value containing any of these characters changes the *structure* of the URL, not just its content. `encodeURIComponent` escapes everything with special meaning (except `'`) so the value stays one opaque blob; `encodeURI` deliberately leaves `&=?#` intact — it's for whole URLs, not for values, and is the classic near-miss.

The server decodes once (`q=tom%20%26%20jerry` → `tom & jerry`); the client must encode exactly once — double-encoding (`%2520`) is the mirrored bug when a proxy or an SDK also encodes.

## How we found it

```js
const term = "tom & jerry";
`/api/search?q=${term}`;                    // /api/search?q=tom & jerry
new URLSearchParams(`q=${term}`).get("q");  // "tom " — the ampersand split it
```

`URLSearchParams` shows what the server actually received. The correct construction is visible in the same API:

```js
new URLSearchParams({ q: term }).toString(); // "q=tom+%26+jerry" — structured, encoded once
```

## The fix

Build query strings structurally, never by interpolation:

```ts
const url = `/api/search?${new URLSearchParams({ q: term, page: "2" })}`;
```

`URLSearchParams` encodes each key and value correctly and once. For path segments (which have a different reserved set, including `/`), use `encodeURIComponent` explicitly. The audit rule: every `` `${` `` inside a URL template whose value is not a number is a bug candidate.

---

## Takeaways (checklist)

1.  `&`, `=`, `#`, `+`, `%` inside a value change the URL's structure — not just its content.
2.  `encodeURIComponent` is for values; `encodeURI` is for whole URLs — mixing them up is the classic near-miss.
3.  Encode exactly once: double-encoding (`%2520`) is the mirrored failure when a layer also encodes.
4.  `new URLSearchParams({...}).toString()` is the structural, hard-to-get-wrong builder.
5.  A search term that "sometimes works" is this bug until the reserved-character fixtures (`&`, `+`, `#`, `%`) are in the test table.


[⬅ Back to articles](../README.md)
