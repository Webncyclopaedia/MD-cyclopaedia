[⬅ Back to articles](../README.md)


# The preview that ate memory: blob URLs never revoked

> A real-world case: a Vite + React file manager. Selecting a file creates a preview via `URL.createObjectURL(file)` and renders it in an `<img>`. Navigating between 50 files created 50 blob URLs; the tab's memory climbed by hundreds of MB and DevTools showed dozens of detached `blob:` entries. Closing the panel released nothing — the URLs were never revoked, and the browser keeps the underlying data alive as long as any URL references it.

## Symptom

Memory grows with every preview/avatar/import created and never comes back: DevTools → Memory shows a growing list of `Blob` objects; the Performance monitor's JS heap climbs linearly with usage. Nothing "leaks" in the classic sense — no forgotten listeners, no detached DOM — the resources are simply never released.

## When it appears

```ts
function preview(file: File) {
  const url = URL.createObjectURL(file);   // ← created, never revoked
  setPreviewUrl(url);
}
```

Any `createObjectURL` without a matching `revokeObjectURL`: previews, avatars, CSV downloads, camera streams. Every URL created holds the file's bytes in memory (or on disk, per browser) until revoked or the document dies.

## The mechanics of the bug

A blob URL is a live reference to an in-memory blob. The browser frees the blob only when the URL is revoked **or** the document unloads. React makes the leak sticky: `setPreviewUrl(url)` keeps the string in state across renders, so even "replacing" the preview leaves the old URL alive in closures, in previous state snapshots, and in any component that held it.

`createObjectURL` in an effect without cleanup is the React-shaped variant: every mount creates a URL, no unmount revokes it.

## How we found it

DevTools → Memory → take a heap snapshot after 20 previews: search for `Blob` — 20 live objects, each the size of its file. Or in the Memory tab of the Performance monitor: the heap staircase with no GC plateau is the visual fingerprint.

## The fix

Revoke when the URL is no longer needed — both patterns:

```ts
// state-based: revoke the previous URL when replacing
setPreviewUrl((prev) => {
  if (prev) URL.revokeObjectURL(prev);
  return URL.createObjectURL(file);
});

// effect-based: cleanup owns the revocation
useEffect(() => {
  const url = URL.createObjectURL(file);
  setUrl(url);
  return () => URL.revokeObjectURL(url);
}, [file]);
```

Also revoke on unmount/navigation for URLs handed to downloads (`<a href={blobUrl} download>` → revoke after the click). For repeated conversions, `URL.revokeObjectURL` is cheap; the discipline is one-to-one: every `create` has exactly one `revoke`, and the revocation lives with the lifecycle that created it.

---

## Takeaways (checklist)

1.  Every `createObjectURL` holds its blob's bytes until `revokeObjectURL` or document death.
2.  The leak is invisible to classic tools — no listeners, no detached DOM; just a growing blob list in the heap snapshot.
3.  Revoke the *previous* URL when replacing a preview, not only on unmount.
4.  In effects, the cleanup function is the natural owner of the revocation.
5.  Download links (`<a download>`) can revoke right after the click; previews revoke on replacement or unmount.


[⬅ Back to articles](../README.md)
