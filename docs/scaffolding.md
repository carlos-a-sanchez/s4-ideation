# Project scaffolding (Option C: co-located agents plus certification evidence)

This is the folder layout for the **implementation repo**, to be used to scaffold it. This ideation repo only holds the design, so it does not have these folders (except the prompts and `.env.example`, which are design inputs to hand over).

Each agent has its own folder with its prompt, its Promptfoo evals and its test data. The guardrail that uses an LLM (the adversarial reviewer) is treated the same way. Whole-flow evals, punch-out bypass tests, logs and the certification artifacts have their own folders.

## Layout

```
src/
  graph.py                     # LangGraph wiring; loads each agent's prompt.md when compiling the graph
  llm.py                       # central function to invoke the LLM + audit logging
  state.py                     # Pydantic state and router/structured-output schemas
  nodes/                       # code-only nodes: guardrails, HT, FAILED, SOLVED
  tools/                       # folder, md, xlsx and database search tools
agents/
  ta/
    prompt.md                  # read by the agent at compile time
    promptfoo/
      promptfooconfig.yaml
      tests/                   # test cases + data (issues and expected output)
  crsa/                        # same structure
  drsa/                        # same structure
  ra/                          # same structure
    templates/                 # resolution templates (cdr_more_than_5.md, ...)
  guardrails/
    adversarial_reviewer/      # same structure (LLM guardrail, final check of resolution.md)
evals/
  workflow/                    # coded end-to-end eval: run_eval.py, cases/ (issues + expected.json), results
  punchout/                    # bypass tests (an issue sent to human-triage must be blocked)
logs/                          # JSONL audit log, one file per run
monitoring/                    # coded report over the audit log (report.py, reports/)
evidence/                      # the five certification artifacts (generated)
  workflow-definition/
  guardrails/
  punchout/
  e2e-success/                 # results/, history.jsonl, report.py, report.md (success rate + trend)
  audit-trail/                 # trace script + sample failure trace
docs/                          # Stage4-ideation.md, workflow-diagram.md, comments.md, ...
data/
  issues/
  resolutions/
  human-triage/
  failed/
  cdr_db.csv
  dsr_attp_ids.csv
  dsr_req_id.csv
.env                           # copy of .env.example: models, eval overrides, retry limits
```

## Where each requirement lives

| Requirement | Location |
|---|---|
| Prompt each agent can read | `agents/<agent>/prompt.md`, loaded by `src/graph.py` when compiling the graph |
| Promptfoo evals and test data per prompt | `agents/<agent>/promptfoo/` (config + `tests/`) |
| Logs | `logs/` |
| Evals for the entire flow (coded, not Promptfoo) | `evals/workflow/`, see `e2e-evaluation-and-monitoring.md` |
| Monitoring while running | `monitoring/` |
| Punch-out bypass evidence | `evals/punchout/`, results copied to `evidence/punchout/` |
| Certification artifacts | `evidence/` |

## Model selection and eval override

Each agent's model is an env var, with a default for any agent without one:

```
MODEL_DEFAULT=...
MODEL_TA=...
MODEL_CRSA=...
MODEL_DRSA=...
MODEL_RA=...
MODEL_ADVERSARIAL_REVIEWER=...
MAX_RETRIES=5
MAX_RETRIES_GR_<GUARDRAIL>=       # optional override per guardrail
```

By default the evals use the same model as the real agent. Set an eval variable to override it. In each `promptfooconfig.yaml` the provider would be:

```
{{ env.EVAL_MODEL_TA | default(env.MODEL_TA) }}
```

(The exact provider syntax is to be confirmed when the first config is built.) Promptfoo's `--providers` command-line flag can also override it for a single run.

Run the evals for one agent from its folder, for example:

```
cd agents/ta/promptfoo && promptfoo eval
```

## Notes
- Pros: the adversarial reviewer has its own prompt and evals, the bypass tests have a home, and the ZIP for the certification is mostly `evidence/`.
- Cons: more folders to maintain, and some stay empty early on.
- It can be built up from the simpler co-located layout (without `evidence/`, `evals/punchout/` and `agents/guardrails/`), so those can be added later.

## Design files in the ideation repo and where they go

The ideation repo keeps these files where they are. When the implementation repo is scaffolded, copy them to the destination below.

| Ideation repo | Implementation repo |
|---|---|
| `agents/ta/prompt.md` | `agents/ta/prompt.md` |
| `agents/crsa/prompt.md` | `agents/crsa/prompt.md` |
| `agents/drsa/prompt.md` | `agents/drsa/prompt.md` |
| `agents/ra/prompt.md` | `agents/ra/prompt.md` |
| `agents/guardrails/adversarial_reviewer/prompt.md` | `agents/guardrails/adversarial_reviewer/prompt.md` |
| `.env.example` | `.env.example` (repo root, then copied to `.env`) |
| `llm-cost.json` | `llm-cost.json` (repo root) |
| `docs/` (design documents) | `docs/` |

The prompt paths are the same in both repos, so the copy keeps the folder structure. The prompts are the source of truth in the ideation repo until the implementation starts. After that, decide which repo owns them to avoid two diverging copies.
