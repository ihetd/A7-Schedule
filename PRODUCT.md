# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack
Static HTML/CSS/JS in one `index.html`, content in `data.json`, hosted on GitHub Pages (public repo ihetd/A7-Schedule). No build step, no backend.

## Users
Medical students of college group A7 in Iraq, mostly on their phones, checking what lectures they have today and tomorrow: before leaving home, between lectures, and the night before. The group representative is the only editor and sends updates to Claude in chat; Claude edits `data.json` and pushes.

## Product Purpose
One link the whole group trusts for the daily schedule: each lecture's topic, doctor, time, hall and a link to the Telegram post that opens the lecture PDF. It replaces scrolling through Telegram to find today's info. Success = students stop asking "what do we have tomorrow?" in the group chat.

## Positioning
Run by the group's own representative, current to the hour, and scoped to exactly one group and one rotation, so it holds nothing irrelevant.

## Operating Context
- Current rotation: Women's Health, the group's last rotation. All lectures are one subject (Women's Health); no per-subject colour coding is needed. Rotation start/end dates are still to be provided by the representative (needed for the progress line).
- Lecture PDFs live in Telegram; each lecture links to its t.me post.
- Iraqi week; Friday is off.

## Capabilities and Constraints
- One page, read by scrolling: no tabs or view switching (the representative found tabs confusing).
- First thing on screen: the next lecture, large. Then the rest of today, tomorrow, the week, exams.
- Announcements (pinned notices that expire), exam dates with countdowns, lecture status (normal / cancelled / moved) with a note.
- Rotation shown with name, dates and progress ("week 3 of 6").
- English content with Arabic labels.

## Brand Commitments
- Name: "A7". Bilingual English + Arabic.
- The representative rejected the first version's colours (teal/orange) and its Arabic font (system Tahoma fallback). Arabic must be set in a proper, well-made Arabic typeface.

## Evidence on Hand
No real schedule data yet: `data.json` holds clearly labelled sample entries. Doctor names, topics, halls, rotation dates and exam dates must never be invented as if real.

## Product Principles
1. Answer "what do I have next?" within one glance.
2. Trust comes from freshness: always show when it was last updated.
3. One scroll, no hidden views.
4. Readable in a hallway on a phone, in sunlight and at night.

## Accessibility & Inclusion
Phone-first, large tap targets, works in light and dark mode, Arabic text set right-to-left in a real Arabic face.
