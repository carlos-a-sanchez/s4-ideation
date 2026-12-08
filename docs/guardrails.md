# Guardrails

Guardrails are separate nodes placed between the workflow steps, never inside an agent. All of them are automated (no human in the loop) and deterministic (code), except the adversarial review (guardrail 6), whose final decision is still made by code.

Common rules for every guardrail:
- It returns `Pass` or `Fail` with a reason, and the verdict is logged in the audit log (step, issue, run id, attempt, verdict, reason)
- A `Fail` sends the issue back to the originating agent while retries are left (`MAX_RETRIES` env var, default 5, with an optional `MAX_RETRIES_<GUARDRAIL>` override per guardrail, see `.env.example`). When the retries are exhausted the issue goes to FAILED
- The retry counter is kept per issue and per guardrail, and it must be below that guardrail's limit (its own variable if set, otherwise `MAX_RETRIES`) for the guardrail to send the issue back
- The shared "to HT" guardrail (2) has no retries: a failure goes straight to FAILED, as in the diagram
- Every guardrail has its own tests (good and deliberately broken inputs) so that it can be verified at any time

Selected options: 1 B, 2 C, 3 C, 4 C, 5 C, 6 C.

## 1. GR: TA to CDR / TA to DSR (option B, keyword cross-check)

Checks the state written by TA, and cross-checks TA's classification with independent code.

- `ISSUE` matches `INC\d+`
- `APP` equals the branch (CDR or DSR)
- `STAGE=COLLECT` and `LAST_STAGE=TRIAGE`
- The issue folder is in `issues/` and `body.md` exists
- Evidence check by code on `body.md`. Deterministic evidence for CDR is the word `CDR` (whole word, case-insensitive) or a 32-character hex string (`[0-9A-Fa-f]{32}`). Deterministic evidence for DSR is the word `DSR` or an ID starting with `RCV`, `RTN`, `SHP` or `SHIP` followed by digits:
  - it fails if there is deterministic evidence only for the other app (for example only DSR evidence but `APP=CDR`)
  - it fails if there is deterministic evidence for both apps, because TA should have punched out with `AMBIGUOUS_CDR_DSR`
  - TA's judgment can go beyond this evidence (typos, variants), so having no deterministic evidence for either app is allowed, but it is logged as `judgment_only`
- Quote check: every quote in `TA_EVIDENCE` appears verbatim in `body.md`, and there is at least one quote. This stops TA from inventing evidence

## 2. GR: to HT, shared by TA, CRSA and DRSA (option C, strict)

Checks that a punch-out is justified and that the handoff is complete.

- `STAGE=HUMAN_REVIEW`, `STAGE_REASON` is one of the allowed reasons, and `LAST_STAGE` matches a reason-to-stage table
- Re-derive the reason by code, independently of the agent:
  - `NO_CDR_IDS`: no 32-hex match (`[0-9A-Fa-f]{32}`) in the body and no attachment
  - `NO_INSTANCE_ID_COLUMN`: an attachment exists but has no `Instance ID` header
  - `NO_DSR_IDS`: no DSR ID matches in the body and no attachment
  - `NO_ATTP_REQUEST_ID_COLUMN`: an attachment exists but has neither `ATTP Request ID` nor `REQUEST_ID`
  - `AMBIGUOUS_CDR_DSR`: it fails if the deterministic evidence (see guardrail 1) points to only one app. TA's quotes must appear in the body
  - `NON_CDR_DSR_RECON_ISSUE`: it fails if the deterministic evidence (see guardrail 1) clearly points to CDR or DSR. A punch-out is the safe direction, so no evidence at all is accepted
- Folder integrity: the issue is still in `issues/` (not moved yet), it is not already in `human-triage/`, and no `resolution.md` exists
- Complete handoff data: `ISSUE`, run id and originating step are available for `handoff.md`
- It blocks any attempt to route an issue with `STAGE=HUMAN_REVIEW`, or located in `human-triage/`, to another node (this is what the bypass tests exercise, see "Punch-out bypass test" in `Stage4-ideation.md`)

## 3. GR: CRSA to RA (option C, strict)

- `search.txt`, `found.txt` and `not_found.txt` exist (`not_found.txt` must exist even when empty)
- The state counts equal the line counts, and `IDs_FOUND + IDs_NOT_FOUND = SEARCH_COUNT`
- Every searched ID is in exactly one of found and not_found, with no duplicates
- Every ID matches `[0-9A-Fa-f]{32}`
- A fresh lookup in `cdr_db.csv` confirms the split (found IDs are in the database, not_found IDs are not)
- Source check: code re-extracts the IDs from the attachment column `Instance ID` (or from the body when there is no attachment) and compares them with `search.txt` as a set of unique values (first occurrence order), to catch dropped or invented IDs
- `STAGE=RESOLUTION`, `LAST_STAGE=COLLECT` and `STAGE_REASON=CDR_SEARCH_TOOL_WORKED`

## 4. GR: DRSA to RA (option C, strict)

- `search.txt`, `found.txt` and `not_found.txt` exist (`not_found.txt` must exist even when empty)
- The state counts equal the line counts, and `IDs_FOUND + IDs_NOT_FOUND = SEARCH_COUNT`
- Every searched ID is in exactly one of found and not_found, with no duplicates
- IDs from the body match the DSR formats (`RCV...`, `RTN...`, `SHP...`)
- A fresh lookup confirms the split, in `dsr_req_id.csv` when `REQ_ID_SEARCH=true` or in `dsr_attp_ids.csv` when it is `false`
- Source check: code re-extracts the IDs from the attachment column (or from the body) and compares them with `search.txt` as a set of unique values (first occurrence order)
- `REQ_ID_SEARCH` agrees with the source: column `REQUEST_ID` or body IDs give `true`, column `ATTP Request ID` gives `false`
- `STAGE=RESOLUTION`, `LAST_STAGE=COLLECT` and `STAGE_REASON=DSR_SEARCH_TOOL_WORKED`

## 5. GR: RA output (option C, template fidelity)

Graded from `resolution.sentinel.json` first (see "RA Sentinel" in `Stage4-ideation.md`), then from `resolution.md`.

`expected_template` is derived from the state in three tiers (0, 1 to 5, more than 5), for CDR, DSR with `REQ_ID_SEARCH=true` and DSR with `REQ_ID_SEARCH=false`.

Sentinel checks:
- `template_used` equals `expected_template`
- 0 IDs not found: `not_found_ids_in_text` is empty, and the attachment is neither copied nor mentioned
- 1 to 5 IDs not found: `not_found_ids_in_text` equals all the IDs in `NOT_FOUND_PATH`, and the attachment is neither copied nor mentioned
- More than 5 IDs not found: `attachment_copied` and `attachment_mentioned` are true, and `not_found_ids_in_text` is empty

File checks:
- `resolution.md` exists, is not empty, and has no unresolved placeholders (`{{ }}`, `<...>`)
- The attached `<issue>_ids_not_found.csv` equals `not_found.txt`, and it does not exist when there are 5 or fewer IDs not found
- The issue number appears in the text

Template fidelity:
- The fixed text of the template appears in `resolution.md`
- The numbers in the text equal the state counts
- The other app's name does not appear (no "DSR" in a CDR issue, and the reverse)
- In the 0 case the text contains no ID-like string (`[0-9A-Fa-f]{32}` or the DSR prefixes), so a hallucinated ID is caught

## 6. Adversarial review of `resolution.md` (option C, rubric with a code gate)

An LLM agent (prompt in `agents/guardrails/adversarial_reviewer/`, model in `MODEL_ADVERSARIAL_REVIEWER`) that runs only after the RA output guardrail passes. It challenges `resolution.md` and does not repeat the deterministic checks. The LLM scores and gives evidence, and code makes the final decision.

Inputs: `resolution.md`, and the facts from the state (`APP`, `IDs_FOUND`, `IDs_NOT_FOUND`, `REQ_ID_SEARCH`).

Rubric, scored by the LLM from 1 to 5 each, with anchored score levels (5, 3 and 1) defined in the prompt so scores are steady between runs:
- Accuracy: the claims match the state (counts, IDs, app)
- Consistency: the text is consistent with the template and the case (0, 1 to 5, more than 5)
- Clarity: the requester can understand it and act on it
- Tone: the message is professional and unambiguous

Output (structured, Pydantic): `scores` per criterion and `findings`, each with the criterion and a `quote` from `resolution.md`.

Code gate, which decides the verdict:
1. Quote check: every `quote` must appear verbatim in `resolution.md` (whitespace differences are tolerated). If a quote is missing, the review is rejected as unsupported and counts as a failed attempt
2. Score threshold: every score must be at or above the limit of its criterion, set in code. Starting values, provisional until calibrated with the eval set: accuracy 5, consistency 5, clarity 4, tone 4. One criterion below its limit is enough to fail
3. Verdict: `PASS` only if the quotes are valid and all scores meet their limits

On a failure, the issue goes back to RA (up to `MAX_RETRIES_GR_ADVERSARIAL`, or `MAX_RETRIES` if not set) and the findings are passed to RA as feedback for the retry. When the retries are exhausted the issue goes to FAILED.

Its Promptfoo evals include good resolutions that must pass and deliberately broken ones (wrong counts, wrong app, a made-up ID in the 0 case) that must fail. The score limits are calibrated with that eval set.

## Open points
- The final score limits for guardrail 6 are calibrated in the implementation repo with the eval set, starting from the values above
