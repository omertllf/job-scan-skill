# job-scan — Persistent Job Search Agent for Claude Desktop

**https://github.com/omertllf/job-scan-skill**

A Claude skill that turns your Gmail job alerts into a daily structured pipeline report. Scans LinkedIn, Glassdoor, and regional job boards; tracks applications and interview stages; grades each role for fit against your CV versions; and detects patterns across your full search history.

Runs in [Claude Desktop](https://claude.ai/download) using Cowork mode.

---

## What it does

Each run:
- Searches Gmail for job alert emails (LinkedIn, Glassdoor, and boards you configure)
- Checks inbox **and** Trash for application confirmations, rejections, and interview invites
- Deduplicates jobs seen across multiple sources or repeated alerts
- Grades each new job H / M / L fit against your seniority, domain, and geography
- Recommends which of your CV versions to use for each role
- Flags H-fit roles you haven't applied to within a configurable number of days as **stale**
- Tracks calibration: are your H-fit grades producing interviews? Which sources perform best?
- Detects patterns: post-interview rejection streaks, dead sources, low interview rates
- Writes a styled HTML report to your local folder
- Persists a JSON database (`job_tracker.json`) so each run builds on the last — no re-grading, no lost history
- Appends a run audit log (`job_scan_runs.json`) for observability

Output is local only — no email is sent.

---

## Prerequisites

| Requirement | Where to get it |
|---|---|
| Claude Desktop | [claude.ai/download](https://claude.ai/download) — free or Pro |
| Gmail connector | Claude Desktop → Settings → Connectors → Gmail |
| Desktop Commander plugin | Claude Desktop → Settings → Plugins → Desktop Commander |

The Gmail connector is **read and label only** — this skill never sends email on your behalf.

---

## Installation

1. Download `job-scan.skill` from this repo (Releases, or the file in the root).
2. Open the file — Claude Desktop shows an install card with a **Save skill** button.
3. Click **Save skill**.

That's it. The skill is now available in every Cowork session.

---

## Configuration (required before first run)

After installing, open the skill's `SKILL.md` to configure it for your setup.

> **How to edit a skill:** Claude Desktop → Settings → Skills → job-scan → Edit

### 1 — Set your paths

```
CV_FOLDER:      Full path to your CV folder
                e.g. C:\Users\yourname\Documents\CV\
                     /Users/yourname/Documents/CV/

REPORT_FOLDER:  Full path where reports and state files are saved
                e.g. C:\Users\yourname\Documents\CV\Job Search\
                     /Users/yourname/Documents/CV/Job Search/
```

### 2 — Define your CV versions

Edit the CV Version Registry table. Each row is one CV file:

```
| Label  | File                  | Target role framing                        |
|--------|-----------------------|--------------------------------------------|
| CV_1   | MyCV_Leadership.docx  | Global delivery / P&L / org-build         |
| CV_2   | MyCV_Engineering.docx | VP Engineering / technical leadership      |
| CV_3   | MyCV_Operations.docx  | Engineering Ops / R&D governance / CoS     |
```

Use as many or as few rows as you have CV files. The more distinct the framings, the more precise the CV recommendations.

### 3 — Add your regional job boards

In Step 1 of the skill, add `from:` Gmail search lines for any job boards you use. The global boards (LinkedIn, Glassdoor) are pre-configured. Regional examples (Israel: Drushim, AllJobs) are commented out — uncomment or replace them with your local boards.

See [`references/setup_guide.md`](references/setup_guide.md) for detailed instructions including how to find sender addresses.

---

## First run

Say: **`scan jobs`**

The skill will:
1. Check your configuration — if any placeholder is still unfilled, it stops and tells you exactly what to fix.
2. Load your CV files.
3. Initialize an empty job database (first run only).
4. Search Gmail for job alert emails.
5. Check Trash for application confirmations and rejections (many ATS systems route these there).
6. Grade every job and recommend a CV version.
7. Write the HTML report to your `REPORT_FOLDER`.
8. Write `job_tracker.json` and `job_scan_runs.json`.
9. Print a summary in chat.

First run takes 2–4 minutes depending on how many job alert emails you have. Subsequent runs are faster — only new jobs are graded.

---

## Daily use

Say `scan jobs` — or schedule it:

> "Run job scan every day at 8am"

Claude Desktop's scheduler triggers the skill at that time. The run fires while the app is open; a skipped run (machine asleep) fires on the next wake.

Open the HTML report in any browser. The report includes:
- Stats bar (H/M/L fit counts, applied, interviews, stale)
- Agent Insights box (patterns, stale alerts, data quality warnings)
- High / Med / Low fit tables with CV recommendation per role
- Application tracker with post-interview rejection highlighting
- CV version key

---

## Known limitations

- **No email send.** The Gmail connector is read/label only. Reports are saved locally only.
- **ATS confirmations often land in Trash.** Most applicant tracking systems send confirmation emails that Gmail filters archive or trash. The skill always searches Trash for application status. If you notice missing applications, check your Trash manually.
- **Large job board digests may be truncated** by the Gmail API. The skill grades from subject + snippet and notes "graded from snippet" in the fit reason.
- **Scheduled runs require Claude Desktop to be open.** There is no background daemon.
- **Fit grading is based on snippet only** — job descriptions are rarely included in alert emails. The skill makes a best-effort grade from title, company, location, and snippet. You can manually override a grade by editing `job_tracker.json`.

---

## File reference

| File | Location | Purpose |
|---|---|---|
| `Job_Scan_YYYY-MM-DD.html` | `REPORT_FOLDER` | Daily HTML report — open in browser |
| `job_tracker.json` | `REPORT_FOLDER` | Persistent job database — do not edit manually |
| `job_scan_runs.json` | `REPORT_FOLDER` | Run audit log — one entry per run |

State schema: [`references/state_schema.md`](references/state_schema.md)

---

## Contributing

Pull requests welcome. The skill logic lives entirely in `SKILL.md` — it's plain Markdown, no code to compile or deploy.

To propose a change:
1. Fork https://github.com/omertllf/job-scan-skill
2. Edit `SKILL.md` (and `references/` files if relevant)
3. Test locally: install the skill, run `scan jobs`, verify the output
4. Open a PR describing what changed and why

**Good first contributions:**
- Additional regional job board sender addresses
- Improved rejection email subject patterns (non-English languages)
- Additional fit grading dimensions
- HTML report CSS improvements

---

## License

MIT
