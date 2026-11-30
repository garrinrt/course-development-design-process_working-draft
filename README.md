# Course Development & Design Process — Shared Model & Review

A single, self-contained web page that presents the proposed **asynchronous online course development & design process** and lets the instructional-design team review it and leave feedback in place.

**▶ Open it here:** https://garrinrt.github.io/course-development-design-process_working-draft/

> **Status:** Working draft, under review by the ID team.

---

## What this is

One file (`index.html`) that does two jobs:

1. **The shared model** — the full proposed process: nine phases, five approval gates, roles, the RACI matrix, the term-anchored calendar, and the key decisions behind it.
2. **A feedback tool** — an opt-in review layer so reviewers can rate any section and leave suggestions without leaving the page.

No install, no build, no accounts — just open the link in a browser.

---

## For reviewers — how to give feedback

1. **Read the process.** Use the left menu to jump between sections. Hover any RACI letter or activity name for a plain-language definition.
2. **Stay in Reviewing mode** (top-right toggle, on by default). Each section shows a **💬** in its header.
3. **Add feedback where you have something to say.** Click **＋ Feedback on this section** (or the **💬**) to open a rating — *Works as-is / Minor tweak / Needs discussion / Blocker* — and a comment box. On the RACI section you can also flag specific roles. Blank sections need nothing.
4. **Track progress.** A green dot marks sections you've commented on, and the toolbar counts them. A **"Saved ✓"** flash confirms your work is being kept as you go.
5. **Submit when done.** Click **Export feedback**, add your name/role/date, then **Copy** or **Download (.md / .csv)** your response and send it to the facilitator.

### Save & resume
- **Automatic:** your answers are saved in *your browser* as you work, so you can close the tab and return to **the same link in the same browser** to continue.
- **Portable:** to continue on a **different device or browser**, or to keep a backup, use **💾 Save progress** (in the Export dialog) to download a small file, then **📂 Load progress** on any device to restore everything.
- Browser storage can be cleared, so **Export is what actually captures your feedback** — do it before you finish.

> Reading only? Flip the toggle to **👁 Reading** to hide the feedback layer entirely and read it as a clean guide.

---

## For the facilitator — collecting & integrating feedback

Because this is a static page with no server, each reviewer sends you their own export.

1. Ask reviewers to **Download .csv** at the end and send it to you (email, Slack, or a shared folder).
2. Collect the CSVs and aggregate them into one view — the CSV columns (`Reviewer, Role, Date, Section, Rating, Roles flagged, Comment`) stack cleanly across reviewers.
3. To keep everything on GitHub instead, reviewers can paste their exported Markdown into a **GitHub Issue** (one per reviewer).

---

## What's inside the page

- **Nine phases** with **five gates** (1 Prototype · 2 DEV complete · 3 ID design review · 4 QA review · 5 release).
- **Roles & authority**, including the delegable PD/PM model and the Senior ID's governance role.
- **RACI matrix** — 25 activities × 8 roles, with a hover definition on every cell and a **"trace one stakeholder"** filter.
- **Triage & calendar** — minor/moderate/major paths and the 90 / 60 / 30-day deadlines with the QA review cycle.
- **Key decisions** — the ten choices the model rests on, each with its reasoning.

---

## Hosting & updating (maintainers)

- The site is **one file: `index.html`.** There is no build step and nothing to configure.
- It's served with **GitHub Pages** (Settings → Pages → *Deploy from a branch* → `main` / root).
- **To update the process or the tool:** replace `index.html` and commit — the live link reflects it within about a minute.

## Privacy & data

- Nothing is sent to a server. Reviewer responses live only in that reviewer's browser until they export and send a file.
- This page is published via **public** GitHub Pages, so treat the content as publicly reachable by anyone with the link. If it needs to be access-controlled, host it somewhere private instead.

---

*This page is a working draft for review; it is not yet an adopted process.*
