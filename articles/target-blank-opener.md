[⬅ Back to articles](../README.md)


# The tab that owned the opener: `target="_blank"` without `rel="noopener"`

> A real-world case: a Vite + React docs site. "Open changelog in a new tab" linked to an external changelog host with plain `target="_blank"`. A security audit flagged it — and the demo made it visceral: a page on the linked site could call `window.opener.location = "https://evil.example/login"` and the *original* tab navigated to a phishing page while the user read the docs in the new tab.

## Symptom

No functional symptom — the link works, the new tab opens. The problem is invisible until exploited: the new page gains a live `window.opener` reference to your page and can navigate, overlay or inspect it (cross-origin restrictions limit reads, but navigation of the opener is allowed).

## When it appears

```tsx
<a href="https://external.example/changelog" target="_blank">
  Changelog
</a>
```

Any `target="_blank"` link to a page you don't control. Older browsers also inherited the opener's `window` reference — modern engines imply `noopener` for `target="_blank"` links by default, but only for **anchors**: `window.open` still grants the opener unless `noopener` is passed explicitly, and older engines/odd embedding contexts remain.

## The mechanics of the bug

`window.opener` is a live handle to the page that opened (or linked to) the new one. Cross-origin, most properties are unreadable, but **navigation of the opener is permitted** — the basis of "reverse tabnabbing": the phishing page in the new tab quietly rewrites the original tab to a lookalike login page; the user, seeing a plausible login, enters credentials.

`rel="noopener"` severs the handle (and implies `noreferrer`, dropping the `Referer` header too). For `window.open`, the third-argument feature string `"noopener"` does the same.

## How we found it

Audit grep:

```bash
grep -rn 'target="_blank"' src/ | grep -v noopener
# every hit is either a bug or a deliberate opener grant
```

Or the live demo: open a page that runs `opener && (opener.location = "https://attacker.example")` and watch your first tab navigate.

## The fix

```tsx
<a href="https://external.example/changelog" target="_blank" rel="noopener noreferrer">
  Changelog
</a>
```

For programmatic opens: `window.open(url, "_blank", "noopener")` (and handle the possibility that it returns `null` — see the popup-blocker article in this series). Linting (`eslint-plugin-react`'s `jsx-no-target-blank`) turns the audit into a build failure.

---

## Takeaways (checklist)

1.  `target="_blank"` grants the new page a live `window.opener` — cross-origin, it can still *navigate* your tab (reverse tabnabbing).
2.  `rel="noopener noreferrer"` severs the handle and drops the `Referer` — the standard pair for external links.
3.  Modern browsers imply `noopener` for `target="_blank"` anchors, but `window.open` does **not** — pass `"noopener"` in the features string explicitly.
4.  The audit is a grep; the enforcement is a lint rule.
5.  Phishing via opener navigation is invisible to the user: the original tab "just" shows a login page they were about to need anyway.


[⬅ Back to articles](../README.md)
