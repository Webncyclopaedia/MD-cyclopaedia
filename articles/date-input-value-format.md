[⬅ Back to articles](../README.md)


# The date field that lied about its format: `<input type="date">` value is always ISO

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | Validation/parsing written against the visible locale format fails for other locales; the value is always `YYYY-MM-DD`; a cleared field reports `""` |
| **Environment** | Any `<input type="date">` used across locales, or fed straight into `new Date(...)` |
| **Root cause** | The value format is locale-independent by spec and the display format isn't readable; `new Date("YYYY-MM-DD")` is midnight UTC — the timezone layer of the same lie |
| **Fix in one line** | Treat `.value` as canonical ISO: validate that shape, model `""` as "not chosen", display with an explicit timezone |

> **TL;DR:** `<input type="date">` displays the date in the user's locale but its `.value` is always `YYYY-MM-DD` — and the display format isn't readable from the DOM. Validation written against the visible format works in one locale and breaks in every other; feeding the value into `new Date(...)` imports the midnight-UTC trap; a cleared field reports `""`, not null. Cure: treat `.value` as the canonical ISO string — validate that shape, model the empty state explicitly, render with `timeZone: "UTC"`.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: a Vite + React booking form. The user sees "01.03.2026" in the native date picker (their locale), the code reads `input.value` expecting that format, and `new Date(value)` returns `Invalid Date` — or silently builds the wrong moment. The UI shows one format, the payload carries another.

</details>

## 🐛 Symptom

The displayed value and `input.value` never match in format: the browser renders the date per the user's locale ("01.03.2026", "3/1/26"), while `.value` is always `"2026-03-01"` — plain ISO, no locale, no time. Parsing code written against the visible format breaks for users in other locales; validation like `/^\d{2}\.\d{2}\.\d{4}$/` passes in Germany and fails everywhere else — or the reverse.

## ⚙️ When it appears

```tsx
const raw = dateInput.value;          // "2026-03-01" — always
const shown = "01.03.2026";           // what the user sees in de-DE

const parsed = new Date(raw);         // ← and this is a different trap entirely
```

Plus the empty-string case: a date field the user cleared reports `""`, not `null` — and `new Date("")` is `Invalid Date` while `Number("")` is `0`.

## 💡 The mechanics of the bug

> [!IMPORTANT]
> The HTML spec defines the `date` input's *value* in the "local date string" format: `YYYY-MM-DD`, always, in every locale. The *display* format is chosen by the browser from the OS locale and is not readable from the DOM (there's no API for "what the user is looking at"). So any pipeline that mixes visible format and value format — copy/paste between fields, regex validation, string manipulation — has two different formats in play.

And the value flows straight into `new Date(...)`: `"2026-03-01"` parses as **midnight UTC** (see the ISO-date article in this series), which is the second, timezone-shaped layer of the same lie.

The map of the two-format gap:

```text
user picks March 1 in the native picker
    │
    ▼
browser displays "01.03.2026"        ← locale format, not readable from the DOM
    │
    ▼
input.value = "2026-03-01"           ← canonical ISO, every locale
    │
    ▼
code written against the visible format
    │
    ├─ regex ^\d{2}\.\d{2}\.\d{4}$ → passes here, fails everywhere else
    └─ new Date("2026-03-01") → midnight UTC → the day slides   ← layer 2
    │
    ▼
user clears the field → value = ""   ← a third state nobody modeled
```

## 🔬 How we found it

```js
const input = document.querySelector('input[type="date"]');
input.value;          // "2026-03-01"
input.checkValidity(); // true — even when your regex validation fails elsewhere
new Date(input.value).getHours(); // locale-dependent: 2 in Berlin, 19 in New York (previous day)
```

> [!TIP]
> Switch the OS locale in settings and re-run the page: `.value` stays `"2026-03-01"`, the display changes — the whole bug in one experiment.

## 🩹 The fix

Treat `input.value` as the canonical ISO string — don't parse it with `Date` for calendar use:

```tsx
const [day, setDay] = useState("");              // "2026-03-01" or ""
<input type="date" value={day}
       onChange={(e) => setDay(e.target.value)} />

// validation on the canonical form, explicit and locale-proof:
const isValidDay = /^\d{4}-\d{2}-\d{2}$/.test(day) && !Number.isNaN(Date.parse(day));
```

Display with an explicit timezone when you must render it:

```ts
new Intl.DateTimeFormat("de-DE", { timeZone: "UTC" }).format(new Date(day + "T00:00:00Z"));
```

Empty string is a first-class state: treat `""` as "not chosen", not as a parse error.

---

## ✅ Takeaways (checklist)

1.  `<input type="date">.value` is always `YYYY-MM-DD` — the visible locale format is display-only and not readable.
2.  Write validation and transforms against the canonical ISO form; never against what the user sees.
3.  An empty date input reports `""` — model it explicitly, or "cleared" becomes "Invalid Date".
4.  `new Date("YYYY-MM-DD")` is midnight UTC: feeding the value straight into `Date` imports the timezone bug.
5.  Test date forms under several OS locales — the value is the same, the display lies differently in each.


[⬅ Back to articles](../README.md)
