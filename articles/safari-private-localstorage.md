[⬅ Back to articles](../README.md)


# The basket that vanished: `localStorage` in Safari private mode

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | In Safari private mode, every `setItem` throws `QuotaExceededError` from the first write; state changes after the throw never run |
| **Environment** | Safari private browsing (and some MDM profiles): any code writing `localStorage` inside event handlers |
| **Root cause** | Private browsing gives zero-quota ephemeral storage by design — writes throw synchronously, reads return null silently |
| **Fix in one line** | A safe storage facade with in-memory fallback; state first, persist last — never depend on storage succeeding |

> **TL;DR:** In Safari private browsing, `localStorage.setItem` throws `QuotaExceededError` on the very first write (zero-quota ephemeral storage by design), and an unguarded call inside a handler kills everything after it — toasts, analytics, even the state update. Cure: wrap storage in a try/catch facade with an in-memory fallback, and structure code as state first, persist last, so the UI works even when persistence fails.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: a Next.js store. A customer in Safari private mode adds three items to the basket, goes to another tab to check a promo code, comes back — the basket is empty. No error in the UI; a `QuotaExceededError` sits in the console from page load. The basket logic is "write every change to localStorage", and every write silently failed from the first click.

</details>

## 🐛 Symptom

In Safari private browsing (and some iOS "Lockdown"-style configurations), `localStorage.setItem` **throws** `QuotaExceededError` on the very first write. Because the throw happens inside an event handler that also updates state, any code after the `setItem` line in that handler never runs — the basket state may not even update in memory. Reads of `getItem` return `null` (or the pre-write value) without throwing.

## ⚙️ When it appears

```ts
function addToBasket(item: Item) {
  basket.push(item);
  localStorage.setItem("basket", JSON.stringify(basket)); // ← throws in private mode
  toast.success("Added");
  analytics.track("add_to_basket"); // ← never runs
}
```

The map of the handler that dies at line three:

```text
private mode: storage quota = 0
    │
    ▼
addToBasket runs
    │
    ▼
basket.push(item)          → memory state updates
    │
    ▼
localStorage.setItem(...)  → QuotaExceededError THROWN
    │
    ├─ toast.success        ← never runs
    ├─ analytics.track      ← never runs
    └─ UI re-render?        ← depends on where the state lives
    │
    ▼
user sees nothing happen    ← the "vanished" basket
```

The console at page load already shows the failed write from the hydration read-modify-write. Users hit it in Safari private mode; some enterprise MDM profiles produce the same error.

## 💡 The mechanics of the bug

Private browsing historically gave the page a **zero-quota ephemeral storage**: writes throw, reads see nothing. Safari never hidden this behind a feature flag — it's the documented failure mode. The error is a `DOMException` named `QuotaExceededError`, thrown synchronously.

> [!IMPORTANT]
> The damage is amplified by two habits: storage calls written inline in handlers (so the exception kills the rest of the handler), and `JSON.parse(localStorage.getItem(...) ?? "null")` patterns that read-before-write at mount, producing a console stack trace everyone scrolls past because "it still works in Chrome".

## 🔬 How we found it

```js
try { localStorage.setItem("__t", "1"); }
catch (e) { console.log(e.name); } // QuotaExceededError in Safari private mode
localStorage.getItem("__t");       // null
```

> [!TIP]
> Reproduce without a phone: Safari → File → New Private Window. The first interaction with the basket surfaces the throw; DevTools shows it in the Console as an uncaught exception in the handler.

## 🩹 The fix

Wrap storage in a safe facade that degrades to memory:

```ts
const memory = new Map<string, string>();

export const storage = {
  get: (k: string) => { try { return localStorage.getItem(k); } catch { return memory.get(k) ?? null; } },
  set: (k: string, v: string) => {
    try { localStorage.setItem(k, v); } catch { memory.set(k, v); }
  },
};
```

Then audit the code path for the real sin: **business logic must not depend on storage succeeding**. Update state first, persist last, and never place actions (toasts, analytics, navigation) after an unguarded `setItem`. For baskets in private mode, in-memory state is the correct degradation — the basket works for the session, it just doesn't survive a reload.

---

## ✅ Takeaways (checklist)

1.  In Safari private mode, `localStorage.setItem` throws `QuotaExceededError` on every write; `getItem` returns null silently.
2.  An unguarded `setItem` inside a handler kills everything after it in that handler — toasts and analytics included.
3.  A safe storage facade (try/catch → in-memory fallback) is the minimum; it also covers corrupted-storage edge cases.
4.  State first, persist last: the UI must work even when persistence fails.
5.  Test the private window of every browser your customers use — "localStorage always works" is an assumption, not a fact.


[⬅ Back to articles](../README.md)
