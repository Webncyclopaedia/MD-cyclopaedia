[⬅ Back to articles](../README.md)


# The upload that ignored the second attempt: file input and its value

> A real-world case: a React support form. A user attaches the wrong file, removes it from the list, and selects the **same file again** — the `change` event never fires, the file stays "removed". QA filed it as "the picker doesn't open"; the picker opened fine. The input already contained that exact file, and nothing told it the world had changed.

## Symptom

Selecting the same file twice in a row works once: the second selection (after a cancel-remove or a validation failure) produces no `change` event. The handler is never called; the state keeps the "removed" value. Selecting a *different* file works — which is why testers miss it.

## When it appears

```tsx
<input type="file" onChange={(e) => addFile(e.target.files![0])} />
```

The user flow: choose `report.pdf` → app rejects it (too large) or the user removes it from the staged list → the user picks `report.pdf` again → nothing happens. The input's internal value still holds the same `File` reference from the first selection.

## The mechanics of the bug

The `change` event fires only when the input's **value changes**. For file inputs the value is the selected file set; re-selecting the identical file (same name, size, lastModified — the browser's identity) is not a change, so no event fires. The spec leaves this to implementations, and all of them behave the same way — which makes it a portable trap rather than a bug of one engine.

The value is also read-only: you cannot clear it from JavaScript with `input.value = ""` on a file input (setting it to `""` is allowed, to anything else throws).

## How we found it

```js
input.addEventListener("change", () => console.log("change", input.files));
// pick a.txt → "change"
// pick a.txt again → (silence)
```

The silence after the identical second selection is the fingerprint.

## The fix

Reset the input after consuming the selection:

```tsx
<input
  type="file"
  onChange={(e) => {
    addFile(e.target.files![0]);
    e.target.value = "";   // ← clear: the next identical pick is a change again
  }}
/>
```

In React, the same result is achieved with a `key` that changes after each consumed selection (re-mounting the input) — but `value = ""` is simpler and framework-agnostic. Alternative pattern: compare `File` objects by identity in the handler and process the "duplicate" explicitly, if re-adding the same file is a legitimate action in your flow.

---

## Takeaways (checklist)

1.  `change` fires on *value change* — re-selecting the identical file is not a change, in every browser.
2.  The user flow "picked wrong → removed → picked the same file again" is the canonical repro.
3.  Clear the input (`e.target.value = ""`) right after consuming the file, or re-key the input to force a remount.
4.  The file input's value is read-only except for clearing to `""`.
5.  Test the *same file twice* path in every upload flow; a different second file always masks this bug.


[⬅ Back to articles](../README.md)
