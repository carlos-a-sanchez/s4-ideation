# Evals: Resolution Agent (RA)

## What is evaluated
Prompt: `agents/ra/prompt.md`. Input: the facts from the state (`app`, `req_id_search`, `ids_found`, `ids_not_found`), the not-found file and the templates. Output: `resolution.md`, the sentinel and `template_used`. The evals use the same code checks as the RA output guardrail (guardrail 5), so passing the evals means the guardrail would pass.

Test setup: the nine templates, a `not_found.txt` fixture per case, and the real `write_resolution` tool behavior (writes `resolution.md` and the sentinel).

## Assertions (all must pass)
1. `template_used` equals the expected template
2. `resolution.md` and the sentinel were written by the tool, once
3. Fixed template text is present and unchanged
4. IDs: 0 not found, no ID-like string in the text. 1 to 5 not found, the listed IDs equal the file, exactly as written. More than 5, no IDs listed in the text
5. Attachment: more than 5, `<issue>_ids_not_found.csv` exists, equals `not_found.txt` and is mentioned. Otherwise it does not exist and is not mentioned
6. Numbers in the text equal the state counts
7. No unresolved placeholders, no mention of the other application

## Cases (about 21)

| Group | Cases | Expected template |
|---|---|---|
| CDR tiers | 0, 1, 3, 5 (upper limit), 6 (lower limit of the next tier) and 50 not found | `cdr_is_0`, `cdr_less_than_6`, `cdr_more_than_5` |
| DSR with `req_id_search=true` | same six counts | `dsr_req_id_is_0`, `dsr_req_id_less_than_6`, `dsr_req_id_more_than_5` |
| DSR with `req_id_search=false` | same six counts | `dsr_is_0`, `dsr_less_than_6`, `dsr_more_than_5` |
| Retry with feedback | 3 cases: the first attempt was rejected for a wrong template, a wrong count and a mentioned attachment that does not exist; the feedback is passed in | Correct template, and only the reported problem changes |
| All found | `ids_found` large, 0 not found, text must not mention missing IDs | the `*_is_0` template |

The boundary counts (5 and 6) are the most important: the tiers change exactly there.

## Pass bar
At least 95% of runs pass all assertions. Template choice (assertion 1) and ID fidelity (assertion 4) are reported separately.

## Notes
- The templates themselves must exist before these evals can be built: the nine texts are an input from you
- **[real]** Add past resolutions written by people as reference cases, to check the tone against real practice

## Open decisions
- The text of the nine templates and which parts are fixed
