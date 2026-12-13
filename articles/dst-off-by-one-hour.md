[⬅ Back to articles](../README.md)


# The reminder that fired an hour late: DST and "tomorrow"

| 🪪 Bug passport | |
| :--- | :--- |
| **Symptom** | Reminders scheduled for "tomorrow 09:00" fire an hour late (or early) — exactly on DST transition mornings, twice a year, in timezone bands |
| **Environment** | Any `Date`-based schedule: millisecond arithmetic (`now + 24h`) or mixed UTC-server/local-client pipelines across a DST boundary |
| **Root cause** | "Tomorrow at 9" is calendar math, `Date + 24h` is clock math — across spring-forward/fall-back they differ by an hour in either direction |
| **Fix in one line** | Calendar roll via `setDate` then `setHours`; one explicit timezone per field end to end; timezone-aware materialization for long-lived schedules |

> **TL;DR:** "Tomorrow at 09:00" is a calendar statement; a `Date` is a moment. Adding 24 hours across a DST boundary lands an hour off the wall clock, and mixing a UTC server with local clients shifts the hour in the pipeline. The bug fires twice a year, in timezone bands, and is unreproducible on any other day. Cure: roll the calendar with `setDate`/`setHours` instead of millisecond arithmetic, keep one explicit timezone per field end to end, and materialize long-lived schedules with a timezone-aware scheduler.

<details>
<summary>🧾 Case background (click to expand)</summary>

> A real-world case: a React reminder app. Users set a reminder for "tomorrow at 09:00". In late October (EU) and early November (US), every reminder scheduled for the DST transition morning fired **an hour late**. The scheduler code is deterministic; the calendar is not.

</details>

## 🐛 Symptom

Reminders scheduled across a DST boundary fire at 10:00 instead of 09:00 (or 08:00). The bug appears twice a year, on exact dates, in a band of timezones — and testing "tomorrow" any other day of the year never reproduces it. The stored timestamps look plausible in every log.

## ⚙️ When it appears

```ts
const remindAt = new Date();
remindAt.setDate(remindAt.getDate() + 1);      // +24h by arithmetic
remindAt.setHours(9, 0, 0, 0);                  // "9 o'clock" of… which day?
```

Or the server-side twin: `new Date(now + 24 * 60 * 60 * 1000)` and then rendering with local formatting. Any "add a day", "add a month", "next week" arithmetic performed on `Date` objects carrying local time.

## 💡 The mechanics of the bug

"Tomorrow at 09:00" is a **calendar** statement; a `Date` is a **moment**. The shift happens when those two representations meet across a DST boundary:

- **Adding 24 hours** to today's 09:00 lands on tomorrow's *10:00 local* (the clock went back an hour at 03:00 → 02:00) — the reminder fires late by exactly the DST shift.
- **Adding 24 hours across spring-forward** lands on 08:00 local — an hour early.
- **`setDate(+1)` then `setHours(9)`** is actually the correct calendar move *if* both steps run on the same zone — but the code above runs `setDate` on a moment that may have already crossed midnight *in UTC*, so the "day" it increments can be the wrong day for the user's local zone.

The deeper trap: the server (UTC, no DST) and the client (local, DST) disagree on what "midnight" and "9am" mean, and any pipeline that mixes them inherits the shift. Twice a year, a band of timezones lights up.

> [!IMPORTANT]
> The bug is biannual, timezone-banded, and unreproducible on any other day — a test suite that doesn't deliberately schedule across the boundary will never see it.

## 🔬 How we found it

> [!TIP]
> Set the machine clock to the night of the transition (or fake `Date` in tests), schedule "tomorrow 09:00" and print the result.

```js
const t = new Date(); t.setDate(t.getDate() + 1); t.setHours(9, 0, 0, 0);
t.toString();
// "Sun Oct 25 2026 09:00:00 GMT+0100" — but this "tomorrow 9am" is 10am by the wall clock,
// because 03:00 became 02:00 overnight.
```

The map of one boundary, two directions:

```text
Oct 25 (EU): clocks go back, 03:00 → 02:00
    │
    ▼
"tomorrow at 09:00", scheduled as now + 24h from today 09:00
    │
    ▼
+24h lands on tomorrow 10:00 local          ← the wall clock moved, the math didn't
    │
    ├── reminder fires at 10:00             ← an hour LATE
    │
    └── spring direction is the mirror:
         +24h lands at 08:00 local          ← an hour EARLY
```

Compare `new Date(y, m, d + 1, 9)` (calendar) with `now + 86400000` (arithmetic) across the boundary — the two disagree by an hour.

## 🩹 The fix

Operate on the calendar, not on the clock:

```ts
// calendar arithmetic: tomorrow, at 09:00 local — DST-safe
function tomorrowAt(hour: number) {
  const d = new Date();
  d.setDate(d.getDate() + 1);   // day rolls over in the local calendar
  d.setHours(hour, 0, 0, 0);    // then pin the wall-clock time
  return d;                     // one zone, chosen explicitly
}
```

Rules that hold twice a year:

- Never express "tomorrow/next month" as milliseconds; use the `Date` methods that roll the calendar (`setDate`, `setMonth`).
- Keep **one timezone** for a given field end to end (see the ISO-date article in this series): a local-midnight `Date` serialized with `toISOString()` is the same bug on the save path.
- For server schedules, store the IANA zone with the reminder and let a timezone-aware scheduler (not `setTimeout` for N days) materialize each occurrence.

---

## ✅ Takeaways (checklist)

1.  "Tomorrow at 9" is calendar math; `Date + 24h` is clock math — across DST they differ by an hour, in either direction.
2.  The bug is biannual, timezone-banded, and unreproducible on any other day — write the boundary-crossing test deliberately.
3.  Prefer `setDate`/`setMonth` (calendar roll) over millisecond arithmetic for date shifts.
4.  Server in UTC + client in local time: mixing them across the pipeline shifts hours; pick one zone per field and keep it explicit.
5.  Long-lived schedules (reminders, bookings, cron-like UIs) must be materialized by a timezone-aware scheduler, not by timers counted in milliseconds.


[⬅ Back to articles](../README.md)
