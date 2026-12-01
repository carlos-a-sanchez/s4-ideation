# Review comments on Stage4-ideation.md

Reviewed against `workflow-diagram.md` (diagram) and `Certification-Requirements.md` (cert).
Status: DONE = fixed in the docs, PARTIAL = addressed but needs more detail, OPEN = nothing done yet.

## 1. Inconsistencies with the workflow diagram

| # | Comment | Status |
|---|---|---|
| 1 | Human Triage was a node in the diagram but not in the doc | DONE. HT is a punch-out terminal node (code, no LLM), documented in "Terminal nodes" |
| 2 | CRSA/DRSA punch-out paths missing in the diagram | DONE. Both reach HT through the shared "to HT" guardrail |
| 3 | Agents moved folders themselves, skipping guardrails | DONE. Only HT, FAILED and SOLVED move folders. Agents only set state |
| 4 | No loop and no End in the diagram | DONE. "Issues folder empty?" check, and HT/FAILED/SOLVED loop back |
| 5 | Ambiguous TA fan-out | DONE. One router after TA, one guardrail per branch |
| 6 | No retry limit on guardrail failures | PARTIAL. `MAX_RETRIES` (in .env) and the FAILED path exist, but the value is not defined |
| 7 | No guardrail after RA | DONE. "GR: RA output" added |
| 8 | Guardrail content undefined | PARTIAL. Initial list of checks in "Guardrails", still to be detailed |
| 9 | Naming and count inconsistencies | DONE. 4 agents, DRSA/CRSA names unified, diagram file renamed |
| 10 | State fields used inconsistently | DONE. State contract added (who writes each field) |
| 11 | TA could not move the folder | DONE. HT does the move |
| 12 | Routing if the body mentions both CDR and DSR | DONE. Punch-out to HT with `STAGE_REASON=AMBIGUOUS_CDR_DSR` (very unlikely scenario, so no further handling) |

## 2. Internal inconsistencies and bugs in the doc

| # | Comment | Status |
|---|---|---|
| 1 | Resolution thresholds inverted (`>5` picked `less_than_6`) | DONE. `>5` now uses `*_more_than_5.md` (list in the attached file), otherwise `*_less_than_6.md` (list inline) |
| 2 | RA needed the ID lists but state held only counts | DONE. Added `FOUND_PATH`, `NOT_FOUND_PATH` and `SEARCH_COUNT`. RA reads the list from `NOT_FOUND_PATH` |
| 3 | DRSA used `NO_CDR_ATTACHMENT` | DONE. Now `NO_DSR_IDS` |
| 4 | ID/column names inconsistent | DONE. `REQUEST_ID` column = `REQ_ID_SEARCH=true`, `ATTP Request ID` column = `false`. Body IDs are always Request IDs (your clarification), so body means `true` |
| 5 | DRSA ID formats had errors | DONE (by you). Replaced with examples. Consider also giving the exact regex or prefixes so evals can check them |
| 6 | DSR database file names inconsistent | PARTIAL. Now `dsr_req_id.csv` / `dsr_db.csv`. Confirm the real names |
| 7 | Missing `Return`s and indentation | DONE. Every exit now returns, and the DRSA search step is clearly after both branches |
| 8 | RA read `REQ_ID_SEARCH` for CDR | DONE. Defaults to `false` and is ignored when `APP=CDR` |
| 9 | Tool lists did not match the steps | DONE. CRSA/DRSA can read `body.md`, RA can write `resolution.md` and copy the not-found file, "move folder" removed from the agents |
| 10 | Unclear where the LLM adds value | PARTIAL. "Node types" table added. Check that each LLM agent has real LLM work that evals can measure (see 3.1) |
| 11 | Typos | DONE. Remaining: the empty `##` heading before "Agents" |

Your CRSA change (look into the body when there is no attachment) is done and verified: reason code is `NO_CDR_IDS`, the HT reason list was still using `NO_CDR_ATTACHMENT` and is now updated, and the CRSA search step was re-indented so it applies to both the body and the attachment paths (as in DRSA). Your CDR ID examples are 32-char hex strings. Consider writing the exact pattern (for example `[0-9A-F]{32}`) so evals can check the extraction, and the same for the DSR prefixes (`RCT`, `RCV`, `SHP`...).

## 3. Gaps against the certification requirements

### 3.1 Workflow Definition
- **Every agent must hit the Stage 3 quality bar (95%+ on real work).** OPEN. The doc lists Promptfoo evals per agent but sets no datasets, metrics or the 95% threshold. CRSA is mostly deterministic tools, so decide whether it counts as a Stage 3 agent, and what its eval measures.
- **The workflow itself must be evaluated as a Stage 3 prompt.** OPEN. Add an end-to-end eval set of ServiceNow issues with expected outcomes (route and resolution).
- **Handoffs and branching documented.** PARTIAL. Diagram, state contract and routing rules exist. Consider a machine-readable workflow definition file in the ZIP.
- **No agents that need regular manual correction.** OPEN. Nothing tracks this yet.

### 3.2 Guardrails
- **Adversarial review agents.** PARTIAL. One is proposed in the guardrails list. Choose the target (TA routing or the RA text), and give it Promptfoo evals.
- **Hooks and sentinel files.** PARTIAL. `PUNCHED_OUT` and `FAILED` sentinels are defined. Hooks are not defined yet. Consider a `.done` sentinel per step.
- **Guardrails between steps, not inside them.** PARTIAL. Guardrails are separate nodes, but the agents still contain checks (attachment, column) in their own logic. That is acceptable only if the guardrails verify the result independently.
- **Automated.** DONE. No guardrail ends in manual review except through HT.

### 3.3 Punch-Out Evidence
- **Fail vs punch-out separated.** DONE. Tool failures and exhausted retries go to FAILED. Only decisions needing a human go to HT.
- **Explicit sign-off points.** PARTIAL. HT writes `handoff.md` with the decision needed. Define what the human decides and how the issue re-enters.
- **Bypass testing.** OPEN. Plan the test (for example force a `PUNCHED_OUT` issue towards RA, show the guardrail blocks it) and save the evidence.

### 3.4 End-to-End Success Rate
- OPEN. Define the success criterion, the test set, a runner that records results per run, and repeated runs to show a trend.

### 3.5 Audit Trail
- **LLM calls.** DONE. Central function logs model, input and output tokens, and cost.
- **Other steps.** PARTIAL. The doc says terminal nodes log with zero tokens and cost. Still to define: guardrail logging, `run_id`, `attempt`, the log format (for example JSONL), the price table, and a script that traces a failure to its origin step.

### 3.6 Packaging
- OPEN. Map repository outputs to the five required artifacts (workflow definition, guardrails, punch-out evidence, success report, audit trail), and consider a README.

## 4. Suggested next priorities
1. Confirm the DSR database file names (2.6) and write the ID patterns for CDR and DSR.
2. Detail the guardrails and pick the adversarial reviewer.
3. Define `MAX_RETRIES`, the success metric, the end-to-end eval set and the audit-log schema.
4. Plan the punch-out bypass test.
