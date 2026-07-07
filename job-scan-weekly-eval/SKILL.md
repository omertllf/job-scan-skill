---
name: job-scan-weekly-eval
description: |
  Weekly performance evaluation agent for job-scan.
  Reads job_tracker.json and job_scan_runs.json produced by the daily job-scan skill.
  Covers: source quality (which boards are worth monitoring), pipeline health
  (are you applying and converting), CV version effectiveness, and week-over-week
  trends. Fit-grade calibration accuracy is NOT included — it requires manually
  confirmed interview/rejection outcomes via the job-scan Status Update Mode.
  Run once per week. Trigger: "run weekly eval", "weekly job search review",
  "how is my job search going", "source quality report".
  Source: https://github.com/omertllf/job-scan-skill
version: 1.1.0
author: omertllf
compatibility:
  requires:
    - desktop-commander
triggers:
  - run weekly eval
  - weekly job search review
  - how is my job search going
  - source quality report
  - job search performance
  - pipeline health
---

# Job Scan Weekly Eval Agent

## Purpose

Answer three questions the daily scan report cannot:
1. **Which sources are worth monitoring?** (Boards producing H-fit leads vs. noise)
2. **Where is my pipeline breaking down?** (Am I applying? Converting to interviews?)
3. **Is my CV assignment working?** (Which CV version correlates with better outcomes)

> **Note on fit calibration**: Grading accuracy (does H-fit predict interviews?) requires
> manually confirmed outcomes — interview invitations, rejections, and offers don't appear
> reliably in Gmail. Use the job-scan **Status Update Mode** ("mark [company] as interview")
> to log outcomes as they happen. Once you have 5+ confirmed outcomes per fit tier,
> calibration data will appear in this report automatically.

---

## Configuration

Must match the paths used in your daily job-scan skill.

```
REPORT_FOLDER = {REPORT_FOLDER}    # same folder as job-scan output
LOOKBACK_DAYS = 7                  # days to count as "this week"
TREND_WEEKS   = 4                  # weeks of history for trend section
```

---

## Pre-flight Check

Before any tool calls: verify `REPORT_FOLDER` does not contain a literal `{`.
If it does, stop and tell the user to configure the skill first.

---

## Step 0 — Read State Files

Read both files:
- `{REPORT_FOLDER}job_tracker.json`
- `{REPORT_FOLDER}job_scan_runs.json`

If either is missing or empty, stop:
> "No data yet — run the daily job-scan at least once first."

Note schema_version in job_tracker.json; warn (but continue) if not "2.0".

---

## Step 1 — Determine Week Scope

- **This week** = today − LOOKBACK_DAYS through today, inclusive.
- `week_runs[]` = job_scan_runs entries with `date` in this window.
- `week_jobs[]` = jobs{} entries with `date_first_seen` in this window.
- Compute `week_start`, `week_end` (YYYY-MM-DD), and ISO week number `week_num`.

---

## Step 2 — Source Quality

From individual job records, group by `source`. For each source compute:
- `total_jobs`
- `h_fit_count` and `h_fit_pct` = h_fit_count / max(total_jobs, 1)
- `applied_count` (jobs with status Applied, Interview, Offer, or Rejected)
- `interview_count` (jobs with status Interview or Offer)
- `conversion_rate` = interview_count / max(applied_count, 1)
- `last_seen` = max(date_first_seen) across all jobs from this source
- `days_since_active` = today − last_seen

**Source verdict** (assign exactly one):

| Condition | Verdict |
|-----------|---------|
| days_since_active > 30 | `DEAD` |
| conversion_rate ≥ 0.30 AND applied_count ≥ 3 | `STRONG` |
| total_jobs ≥ 5 AND conversion_rate < 0.10 AND applied_count ≥ 3 | `WEAK` |
| days_since_active ≤ 14 | `ACTIVE` |
| total_jobs < 3 | `INSUFFICIENT_DATA` |
| default | `ACTIVE` |

---

## Step 3 — Pipeline Health

From `week_runs[]`:
- `new_jobs_this_week` = sum of `jobs_new`
- `stale_this_week` = sum of `stale_flagged`
- `status_changes_week` = sum of `status_changes`

From all jobs in `jobs{}`, count by status:
- `cnt_new`, `cnt_applied`, `cnt_interview`, `cnt_offer`, `cnt_rejected`
- `cnt_total` = sum of all

All-time funnel rates:
- `apply_rate` = cnt_applied / max(cnt_total − cnt_new, 1)
- `convert_rate` = cnt_interview / max(cnt_applied, 1)
- `offer_rate` = cnt_offer / max(cnt_interview, 1)

**Pipeline verdict** (assign exactly one):

| Condition | Verdict |
|-----------|---------|
| cnt_applied + cnt_interview + cnt_offer < 3 | `EARLY` |
| cnt_new ≥ 5 AND apply_rate < 0.15 | `LOW_APPLY` |
| cnt_applied ≥ 5 AND convert_rate < 0.15 | `LOW_CONVERT` |
| convert_rate ≥ 0.25 AND apply_rate ≥ 0.20 | `HEALTHY` |
| default | `BUILDING` |

---

## Step 4 — CV Version Effectiveness

From jobs that have status Interview or Offer, group by `cv_version`:
- `used_count` = all jobs assigned this CV (any status)
- `success_count` = jobs with status Interview or Offer
- `success_rate` = success_count / max(used_count, 1)

Show this section only if at least 2 CV versions each have used_count ≥ 2.

Flag a gap if any two versions have success_rate difference ≥ 0.20 and both
have used_count ≥ 3 — mark the stronger as `PREFERRED`, weaker as `UNDERPERFORMING`.

> **Caveat**: CV effectiveness accuracy depends on manually confirmed interview
> outcomes via Status Update Mode. Low used_count means low confidence.

---

## Step 5 — Week-over-Week Trends

Split all `job_scan_runs` entries into TREND_WEEKS weekly buckets (7-day windows,
most recent = Week 0). For each week compute:
- `week_new_jobs` = sum of `jobs_new`
- `week_status_chg` = sum of `status_changes`
- `week_stale` = sum of `stale_flagged`
- `week_runs` = count of entries

Trend direction (Week 0 vs Week 1, ±20% threshold):
- `new_jobs_trend`: UP / FLAT / DOWN
- `activity_trend`: UP / FLAT / DOWN (based on status_changes)

---

## Step 6 — Generate Recommendations

Apply all matching rules. Rank CRITICAL > WARNING > TIP. Output 3–5 max.

| Severity | Condition | Recommendation |
|----------|-----------|---------------|
| CRITICAL | Source DEAD | "Drop {source} — 0 jobs in 30 days. Remove from scan sources." |
| CRITICAL | LOW_APPLY (cnt_new ≥ 5) | "{cnt_new} roles sitting at New. Apply to H-fit roles within 48h or they go stale." |
| WARNING | Source WEAK | "Deprioritize {source} — {conversion_rate}% interview conversion across {total_jobs} jobs." |
| WARNING | LOW_CONVERT (cnt_applied ≥ 5) | "Applied→interview conversion is {convert_rate}%. Review CV assignment for applied roles." |
| WARNING | stale_this_week ≥ 3 | "{stale_this_week} roles went stale this week. Follow up on Applied roles within 48h." |
| WARNING | CV UNDERPERFORMING (gap ≥ 0.20, both ≥ 3 uses) | "{weak_cv} has a {gap}% lower interview rate than {strong_cv}. Prefer {strong_cv} for this role type." |
| WARNING | 0 outcomes logged (cnt_interview + cnt_rejected == 0 AND cnt_applied ≥ 5) | "No outcomes logged yet. Use 'mark [company] as interview/rejected' after each response to enable calibration." |
| TIP | new_jobs_trend = DOWN | "Fewer new jobs this week ({this_week} vs {last_week}). Check job board alert settings." |
| TIP | EARLY | "Pipeline is early — keep applying. Meaningful stats appear after ~3 weeks of daily scans." |

---

## Step 7 — Write HTML Report

Write to: `{REPORT_FOLDER}Job_Eval_{YYYY}-W{WW}.html`

Single self-contained HTML file, inline CSS only. Match the daily scan report's
visual style (same background, card layout, font).

### Sections (in order):

**1. Header**
- Title: "Job Search Weekly Eval — Week {WW}, {YYYY}"
- Subtitle: "{week_start} → {week_end} · {len(week_runs)} runs · {cnt_total} jobs tracked"

**2. Summary bar** — 5 stat cards:
New this week | Applied (total) | Interviews (total) | Offers (total) | Rejected (total)

**3. Source quality table**
Columns: Source | Jobs seen | H-fit % | Applied | Interviews | Conversion | Last active | Verdict badge
Sort: conversion rate descending. Color-code verdict badges (green=STRONG, amber=ACTIVE, red=DEAD/WEAK).

**4. Pipeline funnel**
Text funnel: Total (N) → Applied (N, X%) → Interview (N, X%) → Offer (N, X%)
Verdict badge + one-line interpretation. Add rejected count as a side note.

**5. CV version effectiveness**
Table: CV Version | Times used | Interviews/Offers | Success rate | Verdict
Include caveat line: "Accuracy improves with more manually confirmed outcomes."
Skip this section if fewer than 2 CV versions have ≥ 2 uses.

**6. Week-over-week trends**
4-week table: Week | New jobs | Status changes | Stale flagged | Trend
Trend arrows: ↑ / → / ↓

**7. Recommendations**
Numbered list, CRITICAL first. Each item: severity badge + text.

**8. Calibration status (always shown)**
If total confirmed outcomes (h+m+l fit_interviews + fit_rejected combined) < 5 per tier,
show a grey banner:
> "Calibration not yet available. Log outcomes with 'mark [company] as interview/rejected'
> in the job-scan skill. Calibration activates when each fit tier has ≥ 5 confirmed outcomes."

If sufficient data exists: show H/M/L interview rates table.

**9. Raw stats (collapsible `<details>`)**
Calibration counters · source outcome counters · run audit summary for the week.

---

## Step 8 — Chat Summary

```
Weekly Eval — {week_start} to {week_end}

Sources:   {N} active · {N} weak/dead — see report for details
Pipeline:  {new_jobs_this_week} new · {cnt_applied} applied · {cnt_interview} interviews
Top rec:   {first recommendation, one line}

Report: {REPORT_FOLDER}Job_Eval_{YYYY}-W{WW}.html
```

If `cnt_interview + cnt_rejected == 0` and `cnt_applied ≥ 3`, append:
```
💡 Log outcomes as they happen — "mark [company] as interview" — to unlock
   fit calibration in future eval reports.
```
