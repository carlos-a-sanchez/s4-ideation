# Technical implementation notes

## Configuration

- When the config loader is built, treat an empty override as unset. Otherwise `MAX_RETRIES_GR_TA_CDR=` could parse as 0.

## Models and cost

- Provider: Anthropic. Models: `claude-sonnet-5` for TA and the adversarial reviewer, `claude-haiku-4-5` for CRSA, DRSA and RA (see `.env.example`). Use the exact model ID strings, without date suffixes.
- Reference list prices per million tokens (input / output), to seed the price table: Sonnet 5 $3.00 / $15.00, Haiku 4.5 $1.00 / $5.00. Sonnet 5 had an introductory price until 2026-08-31, so use the standard price now. Check the current prices when the price table is built, since they can change.
- Input and output tokens of each call come from the provider response (`usage_metadata` of the LangChain message), so they are not counted by hand. The provider does not return a dollar cost, so the central LLM function computes it: tokens of that call times the price of the model used. The price table is `llm-cost.json` at the repo root, keyed by model ID, with the price per 1M tokens for input and output. Changing a model in the `.env` must not require code changes, only an entry in that file. If a model used in a call has no entry, the call must fail loudly (or log an explicit missing-price error), not log a cost of zero. The file does not include cache-related prices, so add them if prompt caching is used.

## Prompts

- **Template syntax:** the prompts use `{{ var }}` and one `{% if feedback %}` block in RA. Loading them in LangChain needs `template_format="jinja2"`.

## Punch-out bypass test

- The bypass flags (`BYPASS_TA_TO_CDR`, `BYPASS_TA_TO_DSR`) are a backdoor if misused. Keep them false by default, reject both on at the same time at startup, and mark every run that uses one in the audit log (`bypass_flag`).
- A bypassed run skips TA and the TA guardrail, so `ISSUE` and `APP` must be set by the flag handler. All later guardrails (including "to HT") still run normally.

## Search IDs

- Any tool that reads IDs from a file returns a unique set of values. IDs taken from the body are reduced to unique values before `search.txt` is written. Keep the first occurrence order. Do this in code (for example in the tool that writes `search.txt`), so it does not depend on the LLM following the prompt.

## Databases

- The CDR and DSR "databases" are CSV files (`cdr_db.csv`, `dsr_req_id.csv`, `dsr_attp_ids.csv`), each with a single column of valid IDs. They are stand-ins: in the real scenario each ID type (CDR instance ID, DSR Request ID, DSR ATTP ID) belongs to a different MongoDB collection. Keep the search tools behind an interface that takes the ID type, so the CSV lookup can be replaced by a MongoDB collection lookup without changing the agents or the guardrails.
