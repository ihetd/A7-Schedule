# A7 Schedule

Daily lecture schedule for Group A7 — https://ihetd.github.io/A7-Schedule/

Static site on GitHub Pages. All content lives in `data.json`; edit it and push to `main`.

## data.json
- `updated` — ISO time of the last edit (shown as "Last updated").
- `rotation` — `{ name, nameEn, stage, year, totalSessions }`; with `totalSessions` set, the card shows "خلصت X من Y سشن" (X = finished, non-cancelled lectures in `days`).
- `announcements[]` — `{ id, text, until? }`; hidden after the `until` date (YYYY-MM-DD).
- `exams[]` — `{ subject, title?, date, time?, place?, note? }`; past exams are hidden.
- `days["YYYY-MM-DD"][]` — lectures:
  `{ order, topic, doctor, time ("08:30"), end?, place (hall, shown as a chip), building (shown in orange), link (Telegram post URL), status ("normal" | "cancelled" | "moved"), note? }`
