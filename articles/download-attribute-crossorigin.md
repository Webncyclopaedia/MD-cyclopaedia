[⬅ Back to articles](../README.md)


# The PDF that opened instead of downloading: the `download` attribute and cross-origin blobs

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | "Download" links navigate to or preview the file instead of saving; the `download` attribute is right there in the markup |
| **Environment** | A `download` attribute on a cross-origin `href` (files moved to a CDN or another domain) |
| **Root cause** | The attribute is a same-origin-scoped hint: for cross-origin URLs the server's `Content-Disposition: attachment` header decides, not the page |
| **Fix in one line** | Set `Content-Disposition: attachment` at the source; proxy through your own origin (BFF) when you can't; blobs stay same-origin |

> **TL;DR:** The `download` attribute is a suggestion scoped by origin: cross-origin, the browser disregards it (Chrome drops the filename, Safari ignores it entirely), because otherwise any page could drop foreign files into the user's Downloads. The server's `Content-Disposition: attachment` header is the only cross-origin-correct authority. Cure: set the header at the source (object metadata or CDN rule), or proxy the file through your own origin and keep the attribute; `URL.createObjectURL` stays same-origin by construction.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: a Next.js site with "Download report (PDF)" links pointing to a CDN. On desktop Chrome — clicking navigates to the PDF in a new tab instead of downloading. The `download` attribute is right there in the markup. On Safari it doesn't even open; it just re-loads the page. Files hosted on the same origin download perfectly.

</details>

## 🐛 Symptom

`<a href="https://cdn.example.com/report.pdf" download="report.pdf">` ignores `download`: the browser navigates to the file (or previews it) instead of saving it. Chrome ignores the *suggested filename*; Safari ignores the whole attribute. Same-origin links with the same markup work.

## ⚙️ When it appears

```tsx
<a href={`https://cdn.example.com/${report.key}`} download={report.name}>
  Download report
</a>
```

Cross-origin `href` + `download` attribute. Very common after moving static files to a CDN or an object storage bucket on another domain — the attribute worked in staging (same origin) and silently stopped mattering in production.

## 💡 The mechanics of the bug

The `download` attribute is a suggestion, and the spec lets the browser disregard it **for cross-origin URLs**: otherwise any page could "download" (i.e., drop files into the user's Downloads folder) content from any other site. Chrome honors cross-origin `download` only when the response carries a `Content-Disposition: attachment` header or the URL is same-origin; Safari is stricter still and additionally honors the filename only from that header.

The attribute is not a command — it is a *hint scoped by origin*.

> [!IMPORTANT]
> The authority over "should this download" for cross-origin files belongs to the server, not to the page that links them.

The map of the ignored hint:

```text
user clicks "Download report"
    │
    ▼
href is cross-origin (CDN domain ≠ page domain)
    │
    ▼
browser checks: same origin?
    │
    ├─ yes → honor the download attribute
    │
    └─ no → check the RESPONSE headers
          │
          ├─ Content-Disposition: attachment → download
          │
          └─ (nothing) → treat as navigation   ← the PDF opens in a tab
```

## 🔬 How we found it

Inspect the response headers of the CDN URL:

```bash
curl -sI https://cdn.example.com/report.pdf | grep -i content-disposition
# (nothing)  ← no disposition header, so the browser treats it as navigation
```

> [!TIP]
> Click the link with the Network tab open: the request type is `document` (a navigation), not a fetch — the browser followed the link because nothing told it otherwise.

## 🩹 The fix

Set the header at the source — the only cross-origin-correct answer:

```http
Content-Disposition: attachment; filename="report.pdf"
Content-Type: application/pdf
```

In S3/CDN terms, that's a metadata field on the object or a distribution function rule. If you can't touch the server, proxy the file through your own origin and keep the attribute:

```ts
// /api/download/[key] route: fetch from CDN, stream back with the header
return new Response(upstream.body, {
  headers: {
    "Content-Type": "application/pdf",
    "Content-Disposition": `attachment; filename="${report.name}"`,
  },
});
```

For small client-generated files, the blob trick stays same-origin by construction:

```ts
const url = URL.createObjectURL(new Blob([data], { type: "application/pdf" }));
a.href = url; a.download = "report.pdf"; a.click();
URL.revokeObjectURL(url);
```

---

## ✅ Takeaways (checklist)

1.  `download` is a same-origin-scoped hint: cross-origin, the server's `Content-Disposition: attachment` decides, not your attribute.
2.  Safari is the strictest — use it as the canary for download links, not Chrome.
3.  Moving files to a CDN or another domain silently breaks every `download` attribute that pointed at them.
4.  Proxy-through-origin (BFF route) is the escape hatch when the storage bucket's headers can't be changed.
5.  `URL.createObjectURL` + `download` works for client-generated files because blob URLs are same-origin.
6.  Test downloads after every infrastructure change to file hosting; the UI didn't change, the origin did.


[⬅ Back to articles](../README.md)
