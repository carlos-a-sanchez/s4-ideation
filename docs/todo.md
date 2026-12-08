# TODO

This repo is for the ideation and design of the solution only. No code is written here: the implementation lives in a separate repo. Every item below is a decision, an input or a design document.

## A. Decisions and inputs only you can provide

- [ ] **DSR ID patterns.** Confirm the prefix list (`RCV`, `RTN`, `SHP`, `SHIP`, others?) and the exact format (digit counts, the `SHIP` suffix). Needed by TA, DRSA, guardrails 1, 2 and 4. See `guardrails.md`
- [ ] **Resolution templates.** Write the real text of the nine templates (`cdr_is_0`, `cdr_less_than_6`, `cdr_more_than_5`, `dsr_req_id_is_0`, `dsr_req_id_less_than_6`, `dsr_req_id_more_than_5`, `dsr_is_0`, `dsr_less_than_6`, `dsr_more_than_5`). Guardrail 5 checks the fixed text of each one
- [ ] **Verify the prices in `llm-cost.json`.** The provider and models are chosen (Anthropic: Claude Sonnet for TA and the adversarial reviewer, Claude Haiku for CRSA, DRSA and RA, see `.env.example`). The prices are in `llm-cost.json` at the repo root, taken from the reference list prices on 2026-12-05. Check them against your actual contract and update the file when prices or models change
- [ ] **Adversarial reviewer score limits** (guardrail 6). Starting values are set (accuracy 5, consistency 5, clarity 4, tone 4, fail if any is below), and the reviewer prompt has anchored score levels. Calibrate them in the implementation repo with the reviewer's eval set. Details in `Adversarial review scores.md`
- [ ] **Retry counter semantics.** Confirm it is per issue and per guardrail, with the default of 5 (`guardrails.md`)
- [ ] **Monitoring alert thresholds** (FAILED rate, HT rate, first-pass rate, cost per issue). Needs real data, so it may stay open until the implementation runs
- [ ] **CRSA and DRSA as Stage 3 agents.** They are mostly tool-driven. Decide what their evals measure (picking the right outcome, copying IDs faithfully) and whether that is enough for the 95% bar
- [ ] **Database file name for CDR.** Optional: rename `cdr_db.csv` to something like `cdr_instance_ids.csv` to match the DSR file names

## B. Design documents still to write

- [ ] **Answer the eval decisions** listed at the end of each document in `evals/` (forwarded mentions for TA; column-name variants, empty column, unreadable attachment for CRSA and DRSA; both columns present for DRSA)
- [ ] **Provide real samples** for the cases marked **[real]** in `evals/`: anonymized ticket bodies, attachments and IDs, plus past resolutions written by people
- [ ] **Review the eval designs** in `evals/` (case lists and pass criteria) and confirm or change them
- [ ] **End-to-end test set.** Fix the size and composition of the labeled cases (categories are in `e2e-evaluation-and-monitoring.md`), and decide whether `E2E_REPEATS=3` is enough
- [ ] **Punch-out bypass test cases.** Write the faulty issues for the four cases in `Stage4-ideation.md` ("Punch-out bypass test"), and confirm you want the two missing-column cases I added
- [ ] **Audit-log schema.** Finalize the fields (listed in `e2e-evaluation-and-monitoring.md`), the log format, how guardrails and non-LLM steps are logged, and the design of the script that traces a failure to its origin step
- [ ] **Reason-to-stage table** for guardrail 2 (which `LAST_STAGE` is valid for each `STAGE_REASON`) and the final list of allowed reasons
- [ ] **`handoff.md` and `failure.md` formats** (fields and layout), written by HT and FAILED
- [ ] **Review `workflow-definition.yaml`.** Check the nodes, edges, conditions and state contract, and confirm the two proposed `STAGE_REASON` values (`GUARDRAIL_RETRIES_EXHAUSTED`, `HT_GUARDRAIL_FAILED`) and the fields it adds to the state (`RUN_ID`, `ATTEMPTS`, `FEEDBACK`, `BYPASS_FLAG`)
- [ ] **Tracking "no agents needing manual correction".** Define how it is measured (for example from HT and FAILED rates, and manual edits to resolutions)
- [ ] **Certification packaging.** Map the repository outputs to the five required artifacts and outline the README for the ZIP

## C. Documentation maintenance in this repo

- [ ] **Turn `Stage4-ideation.md` into the PRD and stories** (the stated purpose of this repo, to be implemented through Open Spec). Remove the "Ideas - Dictation" framing, fix the empty `##` heading before "Agents" and clean up the wording
- [ ] **Refresh `comments.md`.** Several rows are stale (guardrail detail, ID formats, the priorities list at the end)
- [ ] **Check that `workflow-diagram.md` renders** and matches the docs (it has not been rendered yet)

## D. Handoff to the implementation repo

Items to carry over when the implementation starts (not to be done here):

- [ ] Prompts: `agents/ta`, `crsa`, `drsa`, `ra` and `guardrails/adversarial_reviewer` (`prompt.md`)
- [ ] `.env.example` (models, eval overrides, bypass flags, retries, repeats)
- [ ] Specs: `Stage4-ideation.md`, `guardrails.md`, `e2e-evaluation-and-monitoring.md`, `scaffolding.md`, `workflow-diagram.md`
- [ ] `tech-implementation-notes.md` (config, prompts, bypass flags, databases)
- [ ] Certification requirements (`Certification-Requirements.md`) as the acceptance checklist
