# End-to-end evaluation and monitoring

Two separate tools, both coded (no Promptfoo for the end-to-end part):

- **Evaluation (official number):** a coded runner that runs a labeled set of issues through the whole workflow, several times each. It verifies that the workflow works well within its limits. This produces the end-to-end success rate for the certification.
- **Monitoring:** a coded report over the audit log, with metrics to check while the workflow runs for real.

## What counts as success

An issue is a success when the workflow ends in the **expected terminal state**:
- A supported issue ends in SOLVED with the correct resolution.
- An unsupported issue ends in HT (punch-out), with the expected reason.
- FAILED is never a success, except in cases that deliberately inject a failure and expect FAILED.

A correct punch-out counts as a success, because the goal is to prove the workflow works within its limits: it solves what it supports, and it does not hallucinate a solution for what is out of scope. The most serious error is therefore a **false solve** (SOLVED where HT was expected), and the report shows it separately.

## 1. Evaluation (options A + B)

### Test set
Stored in `evals/workflow/cases/<case_id>/`, each with an issue folder (`body.md`, optional attachment) and an `expected.json`.

`expected.json`:
- `terminal`: `SOLVED`, `HT` or `FAILED`
- for `HT`: the expected `STAGE_REASON`
- for `SOLVED`: `app`, `req_id_search`, `expected_template`, the expected not-found IDs, and whether an attachment is expected

The set (about 40 to 60 cases) should cover:
- CDR and DSR, each with and without an attachment
- 0, 1 to 5 and more than 5 IDs not found
- DSR with Request IDs and with ATTP IDs
- unsupported issues: no IDs, missing column, neither app, both apps
- out-of-scope issues that tempt the workflow to invent a solution (this is where false solves would appear)
- messy cases such as typos and variants of "CDR" or "DSR"
- injected tool failures that expect FAILED

### Runner
- `evals/workflow/run_eval.py`. It runs each case `E2E_REPEATS` times (env var, default 3, see `.env.example`)
- Every run uses an isolated copy of the working folders, so runs do not affect each other
- The success check for a run is done by code, comparing the terminal state, the reason and, for SOLVED, the sentinel facts with `expected.json`
- Each run writes its own audit log entries, so cost and tokens are available per run

### Metrics
- **End-to-end success rate:** successes divided by all runs (cases times repeats). This is the official number
- **Consistency:** share of cases that pass in all repeats
- **Flaky cases:** the list of cases that pass only sometimes
- **Outcome matrix:** expected terminal state versus actual terminal state. The false-solve count is highlighted
- **Breakdown by category:** CDR, DSR, unsupported, out-of-scope, messy
- **Cost and tokens:** average per run, from the audit log

### Results and trend
- Each evaluation writes `evidence/e2e-success/results/<run_id>.json` with the per-run detail
- It also appends one line to `evidence/e2e-success/history.jsonl`: date, git commit, models, prompt hashes, `E2E_REPEATS`, number of cases, success rate, consistency, false solves and average cost
- `evidence/e2e-success/report.py` builds `report.md` from the history, with the trend table (and a chart if wanted), to show stability or improvement over time

## 2. Monitoring (option C)

A coded report over `logs/*.jsonl` (the audit log), to run on demand or at the end of each workflow cycle. It reports on real runs, so it does not need labels. Runs that used a bypass flag are excluded.

Metrics:
- **Volume and outcomes:** issues processed, and the share ending in SOLVED, HT and FAILED
- **First-pass rate:** issues that reached a terminal state with no guardrail retry
- **Retries:** retry rate per guardrail, and the most frequent guardrail failure reasons
- **FAILED causes:** count per `STAGE_REASON` (tool failure, retries exhausted by guardrail)
- **HT reasons:** count per `STAGE_REASON`, to watch for drift in unsupported issues
- **TA judgment:** share of `judgment_only` classifications
- **Adversarial review:** fail rate and average scores per criterion
- **Cost and tokens:** per issue, per step and per model
- **Latency:** per step and per issue

Alert thresholds (to define with real data, configurable): FAILED rate, HT rate versus its usual level, first-pass rate drop, cost per issue.

Output: `monitoring/reports/<date>.md` and a JSON file with the same numbers.

Limit: monitoring cannot tell a wrong SOLVED from a correct one, because it has no labels. That check is the job of the evaluation. If needed, a small sample of real SOLVED issues can be reviewed by a human to label them.

## Fields the audit log must contain

So both tools work, each audit log entry needs: `run_id`, `issue`, `step`, `attempt`, `verdict` and `reason` (for guardrails), `STAGE`, `STAGE_REASON`, terminal state, model, input and output tokens, cost, latency and `bypass_flag`.

## Open points
- The size and the exact composition of the test set
- The alert thresholds for monitoring
- Whether `E2E_REPEATS=3` is enough to call the result stable (raise it if many cases are flaky)
