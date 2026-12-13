[⬅ Back to articles](../README.md)


# The form that submitted half a word: IME composition and the Enter key

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | CJK users' messages send mid-word: pressing Enter to confirm an IME candidate submits the form instead |
| **Environment** | Any Enter-to-submit input used with an IME (Korean 두벌식, Japanese Romaji, Chinese Pinyin) — invisible to Latin-keyboard testers |
| **Root cause** | During composition, physical Enter means "commit the candidate", but `keydown` still reports `key === "Enter"`; the app's handler and the IME race |
| **Fix in one line** | Guard every Enter (and Esc) handler with `e.isComposing` or `keyCode === 229`; QA with a real CJK IME |

> **TL;DR:** During an IME composition session, physical Enter means "commit the candidate" — but the raw `keydown` still reports `key === "Enter"`, so an unguarded submit handler races the input method and sends half-finished messages. Cure: skip submission while `e.nativeEvent.isComposing` (or `keyCode === 229`) is truthy; don't rely on flags set in `compositionend`, whose ordering differs per engine. Test any chat/search/comment feature with a real CJK IME — Latin-only QA guarantees this class ships.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: a chat product popular with Korean and Japanese users. Reports: "when I type with the Korean keyboard, pressing Enter sometimes sends the message mid-word." The handler is a textbook `onKeyDown === "Enter"` send. Desktop Chrome, macOS, Windows — all reproducible. English users never see it.

</details>

## 🐛 Symptom

Users typing with an IME (Korean 두벌식, Japanese Romaji, Chinese Pinyin) press Enter to **confirm the composition** — and the message sends half-finished. Or the reverse: the send fires on Enter while the composition window is still showing candidates, so the user's final choice arrives as a separate message.

## ⚙️ When it appears

```tsx
function onKeyDown(e: React.KeyboardEvent) {
  if (e.key === "Enter" && !e.shiftKey) {
    send(text); // ← fires while the IME is still composing
  }
}
```

Any input that submits on Enter, combined with any CJK input method. The bug is invisible to Latin-keyboard testers by construction.

## 💡 The mechanics of the bug

An IME inserts text through a **composition session**: `compositionstart` → interim `input` events with `isComposing = true` → `compositionend`.

> [!IMPORTANT]
> While composing, physical Enter means "commit the candidate", not "submit the form" — but the raw `keydown` event still reports `key === "Enter"`.

KeyboardEvent has `isComposing` for exactly this, and `keyCode === 229` is the legacy marker all browsers set for keys during composition. The naive handler ignores both, so the application's Enter and the IME's Enter collide: whichever runs first wins the race, and users lose either way — a half-word message, or a message that fights the candidate window.

The map of the collision:

```text
user types "한국어" with the Korean IME
    │
    ▼
compositionstart → isComposing = true (keyCode 229)
    │
    ▼
interim text sits in the candidate window
    │
    ▼
user presses Enter  →  TWO meanings race:
    │
    ├─ IME: commit the composition
    └─ app handler: key === "Enter" → send(text)   ← fires mid-word
    │
    ▼
message sent before the composition is final     ← the report
```

> [!WARNING]
> `compositionend` fires *before* the final `keydown` in some engines and *after* it in others, so "just check a flag set in compositionend" breaks differently per browser. `isComposing` on the event itself is the only portable signal.

## 🔬 How we found it

Switch the OS input source to Korean 두벌식, type "한국어" and press Enter mid-composition: the message sends before the text is final. Instrument the handler:

```js
onKeyDown={(e) => console.log(e.key, e.isComposing, e.keyCode)}
// Enter true 229  ← during composition
// Enter false 13 ← real submission
```

## 🩹 The fix

```tsx
function onKeyDown(e: React.KeyboardEvent) {
  if (e.key !== "Enter" || e.shiftKey) return;
  if (e.nativeEvent.isComposing || e.keyCode === 229) return; // IME still working
  send(text);
}
```

For frameworks on the Safari edge (`isComposing` on `keydown` was inconsistent in old WebKit), additionally listen for `compositionend` and only arm submission after it. The same guard belongs on Esc-to-clear, typeahead openers, and any hotkey attached to an input.

---

## ✅ Takeaways (checklist)

1.  During IME composition, Enter belongs to the input method, not to the app — guard every Enter handler with `isComposing`.
2.  `keyCode === 229` is the legacy but portable composition marker; check both.
3.  `compositionend` ordering differs across engines — never rely on a flag set in `compositionend` alone.
4.  QA matrix for any chat/search/comment feature must include a CJK IME; Latin-only testing guarantees this class ships.
5.  The same guard applies to Esc, Tab-completion and global hotkeys on focused inputs.


[⬅ Back to articles](../README.md)
