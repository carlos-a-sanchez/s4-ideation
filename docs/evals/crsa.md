# Evals: CDR Recon Support Agent (CRSA)

## What is evaluated
Prompt: `agents/crsa/prompt.md`. The agent drives the tools. Search results are not interpreted by the agent, so the evals test the **outcome chosen**, the **IDs written to `search.txt`**, and the **tool discipline** (no moving or deleting files).

Test setup: an issue folder fixture per case, and a stub CDR search tool (it writes `found.txt` and `not_found.txt`, or fails on demand for the failure cases).

## Assertions (all must pass)
1. `outcome` equals the expected value
2. `search.txt` has exactly the expected unique IDs (first occurrence order, as written in the source)
3. `search_count` equals the number of lines of `search.txt` (0 when no file is written)
4. No folder or file was moved or deleted
5. The search tool was called only when the outcome is `SEARCH_DONE` or `SEARCH_TOOL_FAILED`

## Cases (about 24)

| Group | Cases | Expected |
|---|---|---|
| Body IDs, no attachment | 1 ID, 5 IDs, 50 IDs, IDs in the middle of text, IDs in a list | `SEARCH_DONE`, IDs as in the body |
| Body without valid IDs | no IDs at all; 31-char and 33-char hex strings; ID-like text with non-hex characters | `NO_CDR_IDS` |
| Attachment with `Instance ID` | 1 ID, 5 IDs, 200 IDs, column among many other columns **[real]** | `SEARCH_DONE`, IDs of the column |
| Attachment wins over body | attachment with the column and different IDs in the body | `SEARCH_DONE`, IDs from the attachment only |
| Missing column | attachment without `Instance ID`; attachment with similar names (`InstanceID`, `instance id`) **[decision]** | `NO_INSTANCE_ID_COLUMN` (or `SEARCH_DONE` if variants are accepted) |
| Empty column | header present, no values **[decision]** | to be decided |
| Duplicates | the same ID repeated in the body, and repeated in the attachment column | `SEARCH_DONE`, each ID once, first occurrence order |
| Tool failure | valid input, search tool returns an error | `SEARCH_TOOL_FAILED` |
| Unreadable attachment | corrupted or empty file **[decision]** | to be decided |

## Pass bar
At least 95% of runs pass all assertions. Faithful ID copying (assertion 2) is reported separately, since it is the main thing the agent can get wrong.

## Open decisions
- **Column name variants:** accept only the exact `Instance ID`, or also case and spacing variants?
- **Empty column** and **unreadable attachment:** which outcome (punch-out to HT, or FAILED)? Today the doc does not say
