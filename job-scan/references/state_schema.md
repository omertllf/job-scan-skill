# Job Tracker State Schema

**File path:** `{REPORT_FOLDER}job_tracker.json`

Read this file at the start of every run (Step 0.5). Write it at the end (Step 7).

---

## Top-level structure

```json
{
  "schema_version": "2.0",
  "last_run": "YYYY-MM-DD",
  "jobs": { "<job_id>": { ...JobRecord } },
  "calibration": { ...CalibrationBlock }
}
```

---

## JobRecord

```json
{
  "id": "first 8 chars of md5(title.lower() + '|' + company.lower())",
  "title": "Job title as scraped",
  "company": "Company name",
  "location": "City / Remote / Hybrid",
  "source": "LinkedIn | Glassdoor | {your board}",
  "url": "Direct URL or empty string",
  "date_first_seen": "YYYY-MM-DD",
  "date_last_seen": "YYYY-MM-DD",
  "days_open": 0,
  "fit": "H | M | L | ?",
  "cv_recommended": "CV_1 | CV_2 | CV_3",
  "fit_reason": "One-sentence rationale (max 15 words)",
  "status": "New | Applied | Rejected | Interview | Offer | Closed",
  "post_interview_rejection": false,
  "status_history": [
    { "date": "YYYY-MM-DD", "status": "New", "note": "" }
  ],
  "stale_flagged": false,
  "stale_days": 0
}
```

**Job ID generation (pseudocode):**
```python
import hashlib
raw = title.strip().lower() + "|" + company.strip().lower()
job_id = hashlib.md5(raw.encode()).hexdigest()[:8]
```

This produces a stable 8-character ID for the same title+company pair, enabling
deduplication across runs and sources.

**days_open** = (today - date_first_seen).days

**stale_flagged** = True when: `fit == "H"` AND `status == "New"` AND
`days_open >= {STALE_DAYS}` (configured in SKILL.md).

**cv_recommended** should match one of the labels defined in your CV Version Registry
in SKILL.md. Use `"—"` if no CV files are configured.

---

## CalibrationBlock

```json
{
  "h_fit_total": 0,
  "h_fit_applied": 0,
  "h_fit_interview": 0,
  "h_fit_rejected": 0,
  "h_fit_offer": 0,
  "m_fit_total": 0,
  "m_fit_applied": 0,
  "m_fit_interview": 0,
  "m_fit_rejected": 0,
  "l_fit_total": 0,
  "l_fit_applied": 0,
  "source_outcomes": {
    "LinkedIn":  { "applied": 0, "interview": 0, "rejected": 0 },
    "Glassdoor": { "applied": 0, "interview": 0, "rejected": 0 }
  },
  "company_rejection_streak": {},
  "patterns": [],
  "last_calibration_run": "YYYY-MM-DD"
}
```

**source_outcomes** — add an entry for each source you configure in Step 1.
The key is the source name used in JobRecord.source.

**company_rejection_streak** — tracks consecutive rejections per company.
Increment by 1 on any Rejected status; reset to 0 on Interview or Offer.

**patterns** — list of plain-language strings written after each calibration pass
(Step 5). Rolling maximum of 10 entries; oldest dropped when limit exceeded. Examples:

- "H-fit interview rate: 2/8 (25%) — grading criteria may be too generous"
- "Source X: 3 applications, 0 interviews — low-signal source, consider deprioritizing"
- "Post-interview rejections: 3 in 14 days — possible gap between CV and interview performance"

---

## Schema versioning

The current schema version is `"2.0"`. If a state file is found with a different
schema_version, re-initialize with empty state and log an integrity_warning.

Future schema changes should increment the version and include a migration note.
