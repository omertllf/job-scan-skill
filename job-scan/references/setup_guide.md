# Setup Guide — Job Scan Agent

Follow these steps once before your first run.

---

## Prerequisites

You need two MCP connectors installed and connected in Claude Desktop:

1. **Gmail MCP** — for reading your job alert emails and application status.
   This connector is read and label only; it cannot send email.

2. **Desktop Commander MCP** — for reading CV files from your local disk and
   writing HTML reports and state files.

Install connectors via Settings → Connectors in Claude Desktop, or via
`claude mcp add` in your terminal.

---

## Step 1 — Create Your Folders

Create two folders (or choose existing ones):

- **CV Folder** — where your current CV `.docx` files live.
  Keep only your active, current CV versions here.
  Create an `Archive\` subfolder for company-specific CVs.

- **Report Folder** — where the agent writes daily HTML reports,
  `job_tracker.json` (the persistent state), and `job_scan_runs.json` (the audit log).
  This can be a subfolder of your CV Folder (e.g. `CV\Job Search\`).

---

## Step 2 — Edit the Configuration Block

Open this skill's `SKILL.md` and fill in the Configuration section:

```
CV_FOLDER:      Replace with the full path to your CV folder
                Windows example: C:\Users\yourname\Documents\CV\
                Mac/Linux example: /Users/yourname/Documents/CV/

REPORT_FOLDER:  Replace with the full path to your report folder
                Windows example: C:\Users\yourname\Documents\CV\Job Search\
                Mac/Linux example: /Users/yourname/Documents/CV/Job Search/

STALE_DAYS:     How many days before an H-fit job you haven't applied to
                gets flagged as stale. Default: 2.

LOOKBACK_DAYS:  How many days back to search Gmail on each run. Default: 30.
```

---

## Step 3 — Define Your CV Versions

Edit the CV Version Registry table in `SKILL.md`. For each CV file:

1. Pick a short **label** (e.g. `CV_Ops`, `CV_Tech`, `CV_Mgmt`).
2. Set **file** to the exact filename in your CV folder (including `.docx`).
3. Write a **target framing** — one line describing what kind of role this CV
   targets. Be specific: the agent uses this description to match CV to job.

Example:
```
| CV_Ops   | MyCV_Operations.docx    | Global delivery / P&L ownership / org-building         |
| CV_Tech  | MyCV_TechLead.docx      | VP Engineering / technical leadership / CTO-adjacent    |
| CV_IC    | MyCV_IndividualContrib.docx | Senior IC / PM / product ownership / no direct reports |
```

The more distinct your framings, the better the CV recommendations will be.

---

## Step 4 — Configure Your Job Board Sources

In `SKILL.md`, Step 1, add `from:` query lines for every job board you subscribe to.

**To find a sender address:**
1. Open Gmail and find a job alert email from the board.
2. Click the sender name to reveal the full email address.
3. Copy the address and add `from:{address} newer_than:{LOOKBACK_DAYS}d` to Step 1.

**Remove or comment out** any boards you don't use (the Israel-specific examples
are commented out by default — uncomment them if you're based in Israel).

---

## Step 5 — Run Your First Scan

Say: `scan jobs` or `run job scan`.

On the first run:
- The agent creates a new `job_tracker.json` from scratch.
- All jobs found are graded (this takes longer than subsequent runs).
- No stale flags will fire (every job just arrived).
- `job_scan_runs.json` is created with run #1.

After the first run, each subsequent run only grades newly seen jobs and carries
forward existing grades — it gets faster and more accurate over time.

---

## Scheduling Daily Runs

To run the scan automatically each day:
1. Say: `schedule job scan every day at 8am` (or your preferred time).
2. Claude Desktop's scheduler will trigger the skill at that time.

Note: the scheduled run only fires while your machine is awake and Claude Desktop
is open. A skipped run fires on the next wake.

---

## Files the Agent Creates

| File | Location | Purpose |
|---|---|---|
| `Job_Scan_YYYY-MM-DD.html` | REPORT_FOLDER | Daily HTML report — open in any browser |
| `job_tracker.json` | REPORT_FOLDER | Persistent job database — do not edit manually |
| `job_scan_runs.json` | REPORT_FOLDER | Run audit log — one record per run |

---

## Troubleshooting

**"No emails found" on first run**
- Verify your Gmail MCP is connected (Settings → Connectors).
- Check that job alert emails actually exist in your inbox. Subscribe to at least
  one job board and wait for an alert email before running.
- Confirm the `from:` addresses in Step 1 match the actual senders in your inbox.

**"CV files not found"**
- Confirm Desktop Commander MCP is connected.
- Verify the CV_FOLDER path in the Configuration section is correct and the folder exists.
- On Windows, use double-backslash in paths if needed: `C:\\Users\\...`

**Report looks unstyled**
- On the first run there is no previous report to copy CSS from. The agent generates
  default CSS. From run 2 onward, CSS is consistent.

**State file appears corrupted**
- Delete `job_tracker.json` from your REPORT_FOLDER. The next run will start fresh.
  You will lose history of previously seen jobs but all grades and calibration will reset.

---

## Privacy Note

All data stays local on your machine. The agent only reads your Gmail via the
Gmail MCP connector (read-only). No data is sent to external servers beyond what
the MCP connector requires for Gmail authentication.
