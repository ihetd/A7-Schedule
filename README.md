# A7 Schedule

Daily lecture schedule for Group A7 — https://ihetd.github.io/A7-Schedule/

Static site on GitHub Pages. All content lives in `data.json`; edit it and push to `main`.

## data.json
- `updated` — ISO time of the last edit (shown as "Last updated").
- `announcements[]` — `{ id, text, until? }`; hidden after the `until` date (YYYY-MM-DD).
- `exams[]` — `{ subject, title?, date, time?, place?, note? }`; past exams are hidden.
- `days["YYYY-MM-DD"][]` — lectures:
  `{ order, subject, topic, doctor, time ("08:30"), end?, place, link (Telegram post URL), status ("normal" | "cancelled" | "moved"), note? }`
