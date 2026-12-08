# Evals: Triage Agent (TA)

## What is evaluated
Prompt: `agents/ta/prompt.md`. Input: the issue body. Output: `app` (CDR | DSR | BOTH | NONE) and `evidence` (quotes). The agent only classifies, so the evals test classification and honest evidence.

## Assertions (all must pass)
1. `app` equals the expected value
2. At least one evidence quote is returned
3. Every quote appears verbatim in the body (no invented evidence)
4. The output follows the schema (no extra fields, valid enum)

## Cases (about 37)

| Group | Cases | Expected `app` |
|---|---|---|
| CDR with the word | 4 bodies that mention CDR in different styles (short, long, in a sentence, in a subject line) | CDR |
| CDR by IDs only | 3 bodies with 32-hex IDs and no keyword | CDR |
| CDR messy | 3 bodies with variants: `cdr` lowercase, `C.D.R.`, a typo of the word **[real]** | CDR |
| DSR with the word | 4 bodies that mention DSR | DSR |
| DSR by IDs only | 4 bodies with IDs starting with `RCV`, `RTN`, `SHP` and `SHIP` and no keyword | DSR |
| DSR messy | 3 bodies with variants: `dsr` lowercase, `D.S.R.`, a typo **[real]** | DSR |
| Both by words | 3 bodies mentioning CDR and DSR | BOTH |
| Both by word and ID | 2 bodies: the word CDR with a DSR ID, and the reverse | BOTH |
| Unrelated | 4 bodies about other topics (access request, report request, generic question) | NONE |
| Empty or minimal | 1 body with almost no text | NONE |
| Look-alike words | 2 bodies with words that contain the letters but are not CDR or DSR | NONE |
| Look-alike IDs | 2 bodies with 31-char and 40-char hex strings (not 32), and an ID-like string with a wrong prefix | NONE |
| Other systems | 2 bodies describing a reconciliation issue of another system | NONE |

## Notes
- The look-alike and "other systems" groups are the ones most likely to expose false classifications
- Include in each group at least one case where the keyword is only inside quoted or forwarded text, to see how the agent judges it **[decision]**: does a forwarded mention count?
- Real bodies of past tickets should replace the synthetic ones in the messy groups

## Pass bar
At least 95% of runs pass all assertions. In addition, report separately the false CDR/DSR rate on the NONE cases, because classifying out-of-scope text as supported is the costly error.

## Open decisions
- Forwarded or quoted mentions of CDR or DSR: do they count as evidence?
- ID-like strings with the right length but no context: should they be classified without a keyword? (The current design says yes, by IDs.)
