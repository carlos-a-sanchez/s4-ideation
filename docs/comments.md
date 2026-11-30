# Review comments on Stage4-ideation.md

Reviewed against `worgflow-diagram.md` (diagram) and `Certification-Requirements.md` (cert).

## 1. Inconsistencies with the workflow diagram

1. **Human Triage is a node in the diagram but not an agent in the doc.** The diagram has an `HT` node. The doc treats it as a folder (`human-triage`) plus an agent-side "move folder" action. Decide which it is. If it is a node, it needs a defined behavior, such as writing a handoff record and ending the run.
2. **Punch-out paths from CRSA and DRSA are missing in the diagram.** The doc has CRSA and DRSA send issues to `HUMAN_REVIEW` for these reasons:
   - `NO_CDR_ATTACHMENT`
   - `NO_INSTANCE_ID_COLUMN`
   - `CDR_SEARCH_TOOL_FAILED`
   - `NO_ATTP_REQUEST_ID_COLUMN`
   - `DSR_SEARCH_TOOL_FAILED`

   In the diagram, only TA can reach HT. CRSA and DRSA can only reach their guardrail and then RES.
3. **Those punch-outs skip the guardrails.** The agents move the folder to `human-triage` themselves, so nothing checks that decision. Route them through the graph, for example an edge to a guardrail and then HT.
4. **The diagram has no start-to-end cycle.** The doc says the workflow runs "until the issues folder is empty". The diagram has no:
   - loop back to Start/TA after RES or HT
   - "issues folder empty" check
   - End node
5. **The TA fan-out is ambiguous.**
   - The diagram draws TA going to three guardrails (CDR, DSR, HT) with no condition labels. The doc describes one conditional edge or router using `.with_structured_output()`.
   - Show one router decision after TA, then one guardrail per branch.
   - Alternatively use a single TA guardrail that checks the routing decision.
6. **There is no retry limit on guardrail failures.**
   - The diagram sends every `Fail` back to the agent (TA, CRSA, DRSA), which can loop forever.
   - The doc doesn't define a max retry count or an escalation path after N failures. That path should probably be punch-out to a human, or fail workflow.
7. **There is no guardrail after RA.** The diagram's guardrails stop at RES, and RES has no output edge. The doc's RA is the only step that writes free text (`resolution.md`), so it needs a post-RA guardrail before the issue moves to `resolutions`.
8. **The doc defines no guardrail content.**
   - The diagram has five guardrail nodes (TA to CDR, TA to DSR, TA to HT, CRSA to RES, DRSA to RES). The doc never says what any of them checks, whether it is code or an adversarial agent, or which state fields it reads.
   - Add a guardrails section. Example checks:
     - `APP` is set and `STAGE` is valid.
     - `found + not_found` equals the number of searched IDs.
     - `search.txt`, `found.txt` and `not_found.txt` exist.
9. **Naming and counts are inconsistent.**
   - The doc says "3 agents" and lists 4.
   - The doc names the agent `DRSA`, but the text also says `DRAS` once.
   - The diagram uses "Gardrail" and the file is named `worgflow-diagram.md`. These are typos.
   - Agent names are `CDR_Recon_Support_Agent` / `CDRRecon Support Agent` in different places.
10. **State field usage differs between steps.**
    - TA sets `LAST_STAGE=TRIAGE` for DSR but not for CDR.
    - TA sets no `APP` for the non-CDR/DSR case, and no `STAGE_REASON` for the CDR/DSR cases.
    - The guardrails will need a consistent state contract. Define a state schema (Pydantic or TypedDict) and list who writes each field.
11. **TA cannot move the folder, but its non-recon branch goes to HT.** TA sets `STAGE=HUMAN_REVIEW` but has no "move folder" tool, and the doc doesn't say who moves it. The doc also doesn't say whether the TA to HT guardrail or the HT node performs the move.
12. **Ambiguous routing if the body mentions both CDR and DSR.** The doc has no rule for this. It currently resolves to CDR by `if/else if` order.

## 2. Internal inconsistencies and bugs in the doc

1. **The resolution thresholds are inverted.** In RA, "`IDs_NOT_FOUND` > 5" selects the `*_less_than_6.md` template, and the else branch selects `*_more_than_5.md`. It should be the other way around. The text for each template is also inverted: the list of IDs is inlined for the large case.
2. **RA needs a list, but the state only holds counts.** `IDs_NOT_FOUND` and `IDs_FOUND` are quantities, but RA must include the IDs in the text and copy "the IDs_NOT_FOUND file". Add `NOT_FOUND_PATH` and `FOUND_PATH` (or the lists) to the state.
3. **DRSA uses the wrong reason code.** With no attachment and no IDs in the body, it sets `STAGE_REASON=NO_CDR_ATTACHMENT`. It should be something like `NO_DSR_IDS`.
4. **DRSA ID names are inconsistent.**
   - The doc uses "ATTP Request ID", `REQUEST_ID`, `ATTP_ID` and `requestId` for what seems to be the same two concepts.
   - Define the column names exactly, and which one maps to `REQ_ID_SEARCH` true or false.
   - Resolve the contradiction: ATTP column gives `REQ_ID_SEARCH=false`, but body IDs give `true`.
5. **The DRSA ID formats have errors.**
   - `RCV<nnnnnnnn[-<nnnnnnnn>]` is missing a closing bracket.
   - `SHP[-]<nnnnnnnn>[SHIP]<nn>` is unclear.
   - The doc says square brackets mean optional and angle brackets mean mandatory, but `<nnnnnnnn>` is then used for digits. Use regexes.
6. **The DSR database file names are inconsistent.** It says `dsr_db.csv or dsr_req_id.db`. The extension is probably `.csv` for both.
7. **Missing `Return` statements and wrong indentation in CRSA and DRSA.** The tool-failed branches don't `Return`, and the DRSA search step is outside the `if/else`, so the control flow is hard to read. In practice this becomes a LangGraph edge, so be explicit about each exit.
8. **RA reads `REQ_ID_SEARCH` for CDR issues, where it is never set.** Define a default.
9. **The folder list and agent tools don't match.**
   - "Agents need tools for... Read the body.md" appears in the global list but not for CRSA, DRSA or RA.
   - The RA has no tool for moving the folder or writing `resolution.md`, and no tool for copying the not-found file.
10. **Where the LLM actually adds value is unclear.** CRSA, DRSA and most of RA are pure deterministic procedures: file exists, column exists, count lines, pick template. Only TA classification and the RA text are LLM tasks.
    - This matters for the cert (see 3.1). Say which nodes are LLM nodes and which are plain code or tools.
11. **Typos.** "Langraph", "bur", "alog", "arent", "promet", "most load", "Retriever", "bellow", "implmement". Also, the doc says the initial heading is "Dictation" and mixes Spanish-style phrasing. Clean it up before it becomes the PRD.

## 3. Gaps against the certification requirements

### 3.1 Workflow Definition
- **Every agent must hit the Stage 3 quality bar (95%+ on real work).** The doc lists Promptfoo evals per agent but sets no datasets, metrics or the 95% pass threshold. Deterministic-only nodes (see 2.10) may not count as Stage 3 agents. Make sure there are at least several real LLM prompts, each with evals.
- **The workflow itself must be evaluated as a Stage 3 prompt.** The doc only plans per-agent evals. Add an end-to-end eval set of ServiceNow issues with expected outcomes (route and resolution).
- **Handoffs and branching must be documented.** The doc describes branches only in prose and in the diagram. Include a workflow definition file, such as a YAML or Markdown with nodes, edges, state contract and conditions, in the ZIP.
- **No agents that need regular manual correction.** Nothing in the doc addresses this, and RA's inverted templates (2.1) would be exactly that.

### 3.2 Guardrails
- **Adversarial review agents are not planned.** The doc only says "deterministic guard rules, mainly code". The cert lists adversarial review agents that challenge prior-step output. Add at least one, for example a reviewer for TA's routing decision or for RA's `resolution.md` text, with its own Promptfoo evals.
- **Hooks and sentinel files are not planned.** Define at least some, for example a `.done`/`.failed` sentinel file per issue per step that the next step verifies, and hooks that run before and after each node.
- **Guardrails must sit between steps, not inside them.** Many checks are currently inside the agents (column exists, attachment exists, tool failed). Those are agent logic, not guardrails. Keep the guardrails as separate nodes.
- **Guardrails must be automated.** This is satisfied by the diagram, but make sure no guardrail failure ends in a manual review except via a defined punch-out.

### 3.3 Punch-Out Evidence
- **Fail vs punch-out are not separated.**
  - `CDR_SEARCH_TOOL_FAILED` and `DSR_SEARCH_TOOL_FAILED` are system failures, but the doc sends them to `HUMAN_REVIEW`. The cert wants "fail workflow" (automated) kept separate from "punch to human" (a decision that shouldn't be left to AI).
  - Missing attachment, missing column and non-CDR/DSR issues can be considered legitimate punch-outs, since they need a human decision.
  - Add a `STAGE=FAILED` path with its own folder or log.
- **Punch-outs are not explicit sign-off points.** Moving a folder is not a stop for sign-off. Define what the human decides, and how the workflow resumes or stops.
- **There is no bypass testing.** The cert requires evidence that someone tried to bypass a punch-out and was blocked. Plan it: for example a test that forces the flow to continue from `human-triage` into RA and shows the guardrail blocks it. Save the evidence.

### 3.4 End-to-End Success Rate
- The doc has no definition of "success", no end-to-end metric and no trend. Define:
  - a success criterion (issue correctly routed and the resolution accepted)
  - a test set of issues
  - a runner that records per-run results across the full workflow
  - repeated runs over time, to show stability or improvement

### 3.5 Audit Trail
- **Logging only covers LLM calls.** The doc requires logging model, input and output tokens, and cost through the central function. That satisfies the per-step model/token/cost data for LLM nodes.
- **Missing fields and coverage:**
  - Add `run_id`, `issue`, `step/node`, `attempt`, timestamp and guardrail verdict, so a failure traces to its origin step.
  - Log the non-LLM nodes and guardrails too ("all workflow steps, not just some"), with zero tokens and cost where it applies.
  - Define where the price table lives for the cost calculation.
  - Define the log format (for example JSONL) and a script that traces a failure.
- **The central LLM function covers only LLM nodes.** Deterministic nodes need a similar central logging hook.

### 3.6 Packaging
- The cert examines a ZIP for five artifacts: workflow definition, guardrails, punch-out evidence, end-to-end success report, audit trail. The doc doesn't plan which repository outputs map to each artifact. Consider adding a README that maps them.

## 4. Suggested priorities
1. Fix the diagram to match the doc: punch-out edges, loop and End, retry limits, post-RA guardrail.
2. Define guardrails (including at least one adversarial reviewer and sentinel files).
3. Separate FAIL from PUNCH-OUT, and plan the bypass test.
4. Define the success metric, the end-to-end eval set and the audit-log schema.
5. Fix the doc bugs (inverted thresholds, wrong reason code, state holding counts only, ID formats).
