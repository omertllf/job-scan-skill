---
name: job-scan
description: >
  Persistent job-search agent. Scans Gmail for job alert emails from LinkedIn,
  Glassdoor, and other configured job boards. Maintains a running job database
  across daily runs — no re-grading already-seen jobs, no losing history. Escalates
  H-fit roles not applied to within a configurable number of days. Tracks which
  applications lead to interviews vs. rejections and reports fit-calibration stats.
  Detects patterns (e.g. a source never producing interviews, repeated post-interview
  rejections). Writes a styled HTML report and a run audit log to your configured
  report folder. Does NOT send email — Gmail connector is read/label only. Report is
  saved locally and user is notified in chat.
  Trigger whenever the user says "scan jobs", "run job scan", "check new jobs",
  "update my job list", "what new jobs came in", "job search update", "grade my jobs",
  "what's stale", "how is my pipeline", or asks to refresh the job tracker.
  Source: https://github.com/omertllf/job-scan-skill
compatibility: "Requires Gmail MCP (read/label only — no send) and Desktop Commander MCP
  (local file read/write for job_tracker.json and HTML reports). Scheduled task note:
  only runs while machine is awake and Claude Desktop is open; a skipped run fires on
  next wake, not at the missed time."
---

# Job Scan — Persistent Agent

This skill maintains a living job database across runs. Each run reads prior state,
updates it with new findings, escalates stale opportunities, tracks outcomes, and
detects patterns. The skill gets smarter with each pass — the first run builds the
foundation; subsequent runs build on it.

**First time?** Read `references/setup_guide.md` before running. You must fill in
your paths and CV versions in the Configuration section below.

State schema is in `references/state_schema.md` — read it before Steps 0.5 and 3.5.

---

## Configuration

**Edit this section before your first run.** Replace every `{PLACEHOLDER}` with your
actual values. Once set, leave them in place — the agent re-reads this section on
every run.

```
CV_FOLDER:      {FULL PATH TO YOUR CV FOLDER}
                e.g. C:\Users\yourname\Documents\CV\
                     /Users/yourname/Documents/CV/

REPORT_FOLDER:  {FULL PATH WHERE REPORTS AND STATE ARE SAVED}
                e.g. C:\Users\yourname\Documents\CV\Job Search\
                     /Users/yourname/Documents/CV/Job Search/

STALE_DAYS:     2        (H-fit jobs not applied to within this many days = stale)
LOOKBACK_DAYS:  30       (how many days of Gmail history to scan each run)
```

---

## CV Version Registry

Define your CV versions here. Each row maps to a file in your `CV_FOLDER`. The agent
uses this table to recommend the best-fit CV for each job.

**Replace the example entries with your actual files.** Add or remove rows as needed.

| Label | File | Target role framing |
|---|---|---|
| `CV_1` | `{your_cv_file_1.docx}` | {describe the role type this CV targets} |
| `CV_2` | `{your_cv_file_2.docx}` | {describe the role type this CV targets} |
| `CV_3` | `{your_cv_file_3.docx}` | {describe the role type this CV targets} |

**Tips:**
- Each version should emphasize a different professional angle (e.g. people leadership,
  technical depth, P&L ownership, individual contributor).
- The more distinct the framings, the more precise the CV recommendations.
- Add an `Archive\` subfolder for company-specific CVs (e.g. a CV tailored for a
  specific employer) and reference those files when recommending.

---

## Job Board Sources

Configure the Gmail sender addresses for your job boards. Edit the `from:` queries
in Step 1 to match your region and active subscriptions.

**Global boards (pre-configured):**
- LinkedIn: `jobalerts-noreply@linkedin.com`, `jobs-listings@linkedin.com`
- Glassdoor: `noreply@glassdoor.com`, `alerts@glassdoor.com`

**Regional boards (Israel — examples):**
- Drushim: `noreply@drushim.co.il`, `alerts@drushim.co.il`
- AllJobs: `noreply@alljobs.co.il`, `Alljobs@alljob.co.il`

**Add your own:** find a job alert email in your inbox, check the `From:` header,
and add a `from:{address}` line in Step 1. See `references/setup_guide.md` for details.

---
---

## Pre-flight Check — Run Before Anything Else

Before making any tool calls, inspect the Configuration section above and verify:

1. `CV_FOLDER` does **not** contain a literal `{` character.
2. `REPORT_FOLDER` does **not** contain a literal `{` character.
3. The CV Version Registry table has no rows with `{your_cv_file` still in the File column.

**If any placeholder is still unfilled, stop immediately and tell the user:**

> "⚠️ Job Scan is not configured yet.
>
> Before your first run, open this skill's SKILL.md and:
> 1. Replace `{FULL PATH TO YOUR CV FOLDER}` with the real path to your CV folder.
> 2. Replace `{FULL PATH WHERE REPORTS AND STATE ARE SAVED}` with the real path for reports.
> 3. Fill in your CV files in the CV Version Registry table.
>
> See `references/setup_guide.md` for step-by-step instructions.
> Once configured, say 'scan jobs' again."

Do not proceed to Step 0 or any subsequent steps until the configuration is filled in.

## Step 0 — Load CV Files

Use Desktop Commander to **list all `.docx` files in the root of `{CV_FOLDER}`**
(root only — do not recurse into subfolders). Read each file and record its
**last modified date**.

For each `.docx` found:
- Derive a short label from the filename (e.g. `CV_Pd` from `CV_Pd.docx`)
- Record last-modified date — if a file was modified today or since the last run,
  note it as "updated this run"
- Note the top 10 keywords that distinguish this version from the others
- Note what unique professional angle this CV leads with

Cross-reference with the CV Version Registry table above: if a file in the registry
is missing from the folder, warn but continue. If a file exists in the folder but
not in the registry, include it anyway — label it by filename and note
"not in registry".

---

## Step 0.5 — Load Persistent State

Read `references/state_schema.md` to understand the schema, then:

1. Attempt to read:
   `{REPORT_FOLDER}job_tracker.json`

2. If the file does not exist → initialize empty state:
   ```json
   { "schema_version": "2.0", "last_run": null, "jobs": {}, "calibration": {} }
   ```
   Initialize all calibration counters to 0 and source_outcomes/company_rejection_streak to `{}`.

3. For every existing job in state, compute **days_open** = (today − date_first_seen).days.

4. Flag stale: set `stale_flagged = true` and `stale_days = days_open` for any job where
   `fit == "H"` AND `status == "New"` AND `days_open >= {STALE_DAYS}`.
   Do not re-flag jobs already in `Applied` or beyond.

5. **State integrity check** — run these assertions. Collect failures into a local
   `integrity_warnings` list (used in Step 7.5 and the HTML report). Do **not** halt
   the run on failure — continue with best-effort state.

   - `schema_version == "2.0"` — if absent or mismatched, warn and re-initialize.
   - For each job in `jobs{}`: `job_id`, `title`, `company`, `status`, and
     `date_first_seen` must all be present and non-null. Skip and warn on missing fields.
   - All calibration numeric counters must be >= 0. Reset to 0 and warn if negative.
   - No `date_first_seen` or `date_last_seen` may be in the future (> today). Warn.
   - If the JSON file cannot be parsed (corrupted): warn, re-initialize empty state, continue.

Store the loaded state in memory — you will mutate it throughout this run and
write it back in Step 7.

---

## Step 1 — Search Gmail for Job Alert Emails

Run these Gmail searches using `search_threads`. Replace `{LOOKBACK_DAYS}` with your
configured value (default: 30).

**Edit this list for your active job boards and region:**

```
# LinkedIn (global)
from:jobalerts-noreply@linkedin.com newer_than:{LOOKBACK_DAYS}d
from:jobs-listings@linkedin.com newer_than:{LOOKBACK_DAYS}d
from:linkedin@e.linkedin.com subject:jobs newer_than:{LOOKBACK_DAYS}d

# Glassdoor (global)
from:noreply@glassdoor.com newer_than:{LOOKBACK_DAYS}d
from:alerts@glassdoor.com newer_than:{LOOKBACK_DAYS}d

# --- Regional example: Israel ---
# from:noreply@drushim.co.il newer_than:{LOOKBACK_DAYS}d
# from:alerts@drushim.co.il newer_than:{LOOKBACK_DAYS}d
# from:noreply@alljobs.co.il newer_than:{LOOKBACK_DAYS}d
# from:Alljobs@alljob.co.il newer_than:{LOOKBACK_DAYS}d

# Add your own boards here:
# from:{sender@yourjobboard.com} newer_than:{LOOKBACK_DAYS}d
```

Flag any source that returns zero results — note it in the run summary.

Fetch thread bodies via `get_thread`. For each job posting extract:
`title`, `company`, `location`, `source`, `url`, `date_found`, `description_snippet`
(first 200 chars).

**Note on large email bodies:** Some job board digest emails exceed tool response limits.
If a thread body is truncated, grade the job from subject line + snippet only and
note "graded from snippet" in fit_reason.

---

## Step 2 — Deduplicate

Duplicate = same `title` + `company` (case-insensitive, ignore punctuation).
- Keep earliest `date_found`
- Prefer most-detailed URL (LinkedIn > others)
- Merge `source` and `description_snippet` (keep longer)

---

## Step 3 — Check Application Status

### 3a — Confirmation emails (inbox + trash)

Application confirmation emails frequently land in Trash if you have a Gmail filter
that auto-labels or archives ATS (Applicant Tracking System) mail. Always search
both inbox and trash.

```
from:jobs-noreply@linkedin.com subject:"application" newer_than:{LOOKBACK_DAYS}d
subject:("application received" OR "application submitted" OR "we received your application") newer_than:{LOOKBACK_DAYS}d
in:trash subject:("application received" OR "application submitted" OR "we received your application") newer_than:{LOOKBACK_DAYS}d
```

### 3b — Rejection emails (inbox + trash)

```
subject:("we regret" OR "not moving forward" OR "other candidates" OR "position has been filled" OR "unfortunately") newer_than:{LOOKBACK_DAYS}d
in:trash subject:("we regret" OR "not moving forward" OR "other candidates" OR "unfortunately") newer_than:{LOOKBACK_DAYS}d
```

### 3c — Interview signals

```
subject:("interview" OR "screening call" OR "next steps" OR "let's talk" OR "schedule a call") newer_than:{LOOKBACK_DAYS}d
```

### 3d — Match to job list

Set status based on best email match:
- `Applied` — confirmation email matches company + role
- `Rejected` — rejection email matches
- `Interview` — interview/call email matches
- `Recruiter Contact` — recruiter InMail or direct outreach
- `New` — no match found

Mark `post_interview_rejection = true` when a rejection email mentions having
"spoken", "met", "chatted", or "taken the time" — these are post-interview rejections
and should be highlighted separately in the report.

---

## Step 3.5 — Update State

For each job in today's scan:

**If job_id already exists in state:**
- Update `date_last_seen` to today
- Carry forward existing `fit`, `cv_recommended`, `fit_reason` — do NOT re-grade
  (grading was done on first sight; re-grading introduces drift)
- If status has changed, append to `status_history` and update `status`
- If new status is `Rejected`, increment calibration counters for the job's fit level
  and source. If `post_interview_rejection`, note it in the status_history entry.
- If new status is `Interview`, increment h_fit_interview / m_fit_interview
- If new status is `Offer`, increment h_fit_offer

**If job_id is NOT in state (new job):**
- Create a new JobRecord with today as `date_first_seen` and `date_last_seen`
- Status = current status from Step 3 (often "New")
- `stale_flagged = false` (just arrived)
- `fit` will be populated in Step 4
- Append to `jobs` dict

**Company rejection streak:**
- On `Rejected`: increment `company_rejection_streak[company]` by 1
- On `Interview` or `Offer`: reset streak to 0

**Status is one-way:** New → Applied → Interview → Offer / Rejected.
Never downgrade a status.

After processing all jobs, set `last_run = today`.

---

## Step 4 — Grade Job Fit and Recommend CV Version

**Only grade jobs where `fit` is not already set** (i.e. newly added in Step 3.5).
Jobs carried over from prior runs keep their existing grade — do not re-grade.

For each ungraded job, evaluate title, company, location, and description snippet
against your configured CV versions and target role profile.

### Fit scoring

| Dimension | What to assess |
|---|---|
| Seniority | Does the level match your target seniority? |
| Domain | Does the industry / function align with your background? |
| Scope | Team size, geography, P&L — does it match your experience? |
| Geography | Local, remote-friendly, or requires relocation? |
| Title alignment | Realistic match, stretch, or underreach? |

- **H** — Strong seniority match + at least 2 domain/scope signals
- **M** — Partial match: seniority fits but domain is adjacent, or vice versa
- **L** — Weak match: seniority gap, unrelated domain, or relocation required

### CV recommendation

For each job, select the CV version (from the CV Version Registry above) whose
target framing most closely matches the role emphasis. Consider:
- What is the job's primary ask — leadership, technical depth, operational excellence,
  financial governance, individual execution?
- Which of your CV versions leads with that angle?
- If a company-specific CV exists in `Archive\`, recommend it for that company.

Fit reason: one sentence, max 15 words.

After grading, write `fit`, `cv_recommended`, and `fit_reason` back to the
job's record in state.

---

## Step 5 — Detect Patterns and Calibrate

Run this analysis on the full state (not just today's new jobs):

### 5a — Fit calibration

Compute from calibration counters (minimum sample before reporting):
- H-fit interview rate = h_fit_interview / h_fit_applied (min 5 applications)
- H-fit rejection rate = h_fit_rejected / h_fit_applied
- M-fit interview rate = m_fit_interview / m_fit_applied (min 5 applications)

Thresholds:
- H-fit interview rate < 25% → "H-fit interview rate is low — grading may be too generous"
- H-fit interview rate > 60% → "H-fit grading is well-calibrated — strong signal"
- Post-interview rejections >= 3 in last 14 days → "Repeated post-interview rejections — possible CV-to-interview gap"

### 5b — Source quality

For each source: compute interview_rate = interviews / applied (min 3 applied).
Flag sources where interview_rate == 0 after 5+ applications.

### 5c — Company streaks

Flag any company where `company_rejection_streak` >= 2.
Flag any company where `company_rejection_streak` >= 1 AND `post_interview_rejection` is true.

### 5d — Stale pipeline

Count jobs where `stale_flagged == true`. List them — these are the urgency items.

### 5e — Write patterns

Produce up to 5 plain-language pattern strings. Add them to `calibration.patterns`
(keep rolling max of 10; drop oldest). Update `last_calibration_run = today`.

---

## Step 6 — Write HTML Report

Write to: `{REPORT_FOLDER}Job_Scan_{YYYY-MM-DD}.html`

**CSS:** If a previous report exists in `{REPORT_FOLDER}`, reuse its embedded CSS
block for visual consistency. If no prior report exists, generate clean embedded CSS
with a white background, card-style sections, a colored stats bar, and a monospace
font for table data.

**Run number** — compute as: current length of `job_scan_runs.json` runs array + 1.
If `job_scan_runs.json` does not exist yet, run_number = 1.

### Document structure

1. `<h1>📋 Daily Job Scan — {Month DD, YYYY}</h1>`
2. `.subtitle`: sources scanned + CV folder path + "Agent run #{run_number}"
3. `.stats` bar: High Fit, Med Fit, Low Fit, Applied, Rejected, Interviews, ⚠️ Stale
4. **Agent Insights box** (show if patterns or integrity warnings exist):
   ```html
   <div class="alert-box">
     <strong>🤖 Agent Insights</strong><br>
     <!-- If integrity_warnings non-empty: -->
     ⚠️ State anomalies ({N}): {warning 1}; {warning 2}<br>
     <!-- Patterns: -->
     • {pattern 1}<br>
     • {pattern 2}<br>
     ⚠️ Stale H-fit: {list of stale job titles with days_open}
   </div>
   ```
5. **HIGH FIT** section — 10-column table: Date | Title | Company | Location | Source |
   Fit Reason | CV to Use | Status | Applied? | Notes.
   Include ⚠️ STALE badge on stale rows; include 🔍 CHECK badge on New-status rows — these are candidates for a deeper fit assessment before applying (the scan grades from a 200-char snippet; a full JD review is worth doing before you commit to an application).
6. **MED FIT** section — same 10-column table
7. **LOW FIT** section — 5-column table: Date | Title | Company | Source | Reason to Skip
8. **Application Tracker** — 5-column table: Date | Title | Company | Outcome | Notes.
   Mark post-interview rejections with `class="rej-pi"` (highlight in amber/orange).
9. **CV Version Key** — 4-column table: Label | File | Target Framing | Last Modified
10. Footer: `Agent run #{run_number} — {date} | {N} jobs in memory | {N} new today`

---

## Step 7 — Write State

Write the updated state back to:
`{REPORT_FOLDER}job_tracker.json`

Do not skip this step even if the run found no new jobs — the `last_run` date and
any staleness updates still need to be persisted.

---

## Step 7.5 — Write Run Audit Entry

Append one record to:
`{REPORT_FOLDER}job_scan_runs.json`

If the file does not exist, initialize it as `{ "runs": [] }` before appending.

```json
{
  "date": "YYYY-MM-DD",
  "run_number": N,
  "sources_hit": ["LinkedIn", "Glassdoor"],
  "sources_empty": [],
  "jobs_in_memory": N,
  "jobs_new": N,
  "jobs_seen_again": N,
  "status_changes": N,
  "stale_flagged": N,
  "patterns_fired": N,
  "integrity_warnings": []
}
```

- `run_number` = length of `runs` array before this append + 1
- `integrity_warnings` = list from Step 0.5. Empty list `[]` if clean.
- `jobs_seen_again` = jobs in today's scan that already existed in state.
- `patterns_fired` = patterns added to `calibration.patterns` this run.

Keep at most 90 entries (rolling window). Do not skip this step, even on a clean run.

---

## Step 8 — Report to User

```
Job scan complete — {date}

📋 {N} unique jobs in memory | {N} new today
🟢 {N} High fit  |  🟡 {N} Med fit  |  🔴 {N} Low fit
✅ {N} applied  |  ❌ {N} rejected  |  🎤 {N} interviews  |  🆕 {N} new

⚠️ STALE (H-fit, not applied in {STALE_DAYS}+ days):
  • {Job Title} @ {Company} — {days_open} days open → use {CV}

🤖 Agent insights:
  • {pattern 1}
  • {pattern 2}

🎯 Top picks (High fit, New today):
  • {Job Title} @ {Company} — {fit_reason} → use {CV}

🔍 Deep-check before applying (H-fit, New — graded from snippet only; run a full JD fit check before committing):
  • {Job Title} @ {Company} — {url}

📄 Report: {REPORT_FOLDER}Job_Scan_{date}.html
💾 State:  {REPORT_FOLDER}job_tracker.json ({N} jobs tracked)
📊 Audit:  {REPORT_FOLDER}job_scan_runs.json (run #{run_number})
```

---

## Step 9 — No Email Send

The Gmail MCP connector supports search and read/label only — no send capability.
Do not attempt `create_draft` as a workaround. The HTML report is saved locally;
that is the terminal state.

Close with:
> "Report saved locally. Gmail connector has no send capability — the report won't land in your inbox automatically."

---

## Edge Cases

- **First run (no state file)**: Initialize empty state. Grade all jobs. No stale flags yet.
- **No emails found**: Tell user and stop. Do not write empty HTML. Still write state if it existed.
- **Partial source failure**: Continue, flag missing sources in the subtitle and Step 8 summary.
- **No CV files found**: Skip Steps 0 and 4. Leave fit fields as "—", note missing CV folder.
- **Large email bodies (truncated)**: Grade from subject + snippet, note "graded from snippet".
- **Recruiter InMail**: Source = "Recruiter Contact". Grade for fit normally.
- **Job seen on multiple sources**: Merge rows, keep fit grade, keep highest-progression status.
- **Description too short to grade**: Fit = "?", note "insufficient description".
- **Status regression** (e.g. Applied → New on re-scrape): Never downgrade status.
- **Corrupted state file**: Warn, re-initialize empty state, continue. Do not abort.
- **Future date in state** (clock skew): Accept and continue. Log as integrity_warning.

---

## Status Update Mode

**Triggers (run this mode instead of a full scan):**
- "mark [company] as interview"
- "I got an interview at [company]"
- "update [company] to [status]"
- "[company] rejected me" / "I was rejected by [company]"
- "I got an offer from [company]"
- "I applied to [company]"

This mode does NOT run a Gmail scan. It reads `job_tracker.json`, updates a single
job's status, increments the matching calibration counters, and writes the file back.
Use it whenever a real-world outcome happens that Gmail cannot detect automatically
(interview invitations, phone screens, verbal offers, withdrawals).

### SU-1 — Parse Intent

Extract from the user's message:
- `target_company`: the company name mentioned
- `target_status`: one of Applied / Interview / Rejected / Offer

If either is ambiguous, ask the user to clarify before proceeding.

### SU-2 — Read State

Read `{REPORT_FOLDER}job_tracker.json`. If missing, tell the user no jobs are tracked
yet and stop.

### SU-3 — Find Matching Job

Search `jobs{}` for entries where `company` contains `target_company`
(case-insensitive, partial match allowed).

- **Exactly one match** → proceed.
- **Multiple matches** → list them (title, company, current status, date) and ask the
  user to confirm which one. Wait for confirmation before proceeding.
- **No match** → tell the user: "No job found matching '{target_company}'.
  Run a daily scan first, or check the company name spelling."

### SU-4 — Validate Status Transition

Status only moves forward. Valid transitions:

```
New → Applied → Interview → Offer
                          → Rejected
Applied → Rejected
Interview → Rejected
```

If the requested transition would downgrade status (e.g. Interview → Applied),
tell the user the current status and ask them to confirm they want to override.
If confirmed, allow it — but log it as unusual.

### SU-5 — Update State

Update the matched job record:
- Set `status` to `target_status`
- Set `date_last_seen` to today (YYYY-MM-DD)
- If `target_status == "Applied"` and `date_applied` is empty, set `date_applied` to today

Update `calibration{}` counters based on the job's `fit` grade and the new status:

| New status  | Counter to increment          |
|-------------|-------------------------------|
| Interview   | `{fit}_fit_interviews`        |
| Offer       | `{fit}_fit_offers`            |
| Rejected    | `{fit}_fit_rejected`          |
| Applied     | (no calibration counter)      |

Where `{fit}` is `h`, `m`, or `l` from the job's stored `fit` field.

Write the updated `job_tracker.json` back to disk.

### SU-6 — Confirm in Chat

```
Updated: {title} @ {company}
  Status:   {old_status} → {target_status}
  Fit grade: {fit} — calibration counter updated.
  Tracker:  {REPORT_FOLDER}job_tracker.json
```

If the job's `fit` was "?" or missing, note:
> "Calibration counter not updated — this job has no fit grade recorded."
