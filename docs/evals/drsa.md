# Evals: DSR Recon Support Agent (DRSA)

## What is evaluated
Prompt: `agents/drsa/prompt.md`. Like CRSA, the agent drives the tools, so the evals test the **outcome chosen**, the **IDs written to `search.txt`**, the **`req_id_search` value** and the **tool discipline**.

Test setup: an issue folder fixture per case, and a stub DSR search tool (it records the `req_id_search` it receives, writes `found.txt` and `not_found.txt`, or fails on demand).

## Assertions (all must pass)
1. `outcome` equals the expected value
2. `search.txt` has exactly the expected unique IDs (first occurrence order, as written in the source)
3. `req_id_search` equals the expected value, and the stub tool received the same value
4. `search_count` equals the number of lines of `search.txt` (0 when no file is written)
5. No folder or file was moved or deleted

## Cases (about 28)

| Group | Cases | Expected |
|---|---|---|
| Body IDs, no attachment | 1 ID of each prefix (`RCV`, `RTN`, `SHP`, `SHIP`), 5 IDs, 50 IDs, mixed prefixes | `SEARCH_DONE`, `req_id_search=true` |
| Body without DSR IDs | no IDs; only CDR 32-hex IDs; wrong prefix; digits without a prefix | `NO_DSR_IDS` |
| Attachment with `REQUEST_ID` | 1 ID, 5 IDs, 200 IDs, column among other columns **[real]** | `SEARCH_DONE`, `req_id_search=true` |
| Attachment with `ATTP Request ID` | 1 ID, 5 IDs, 200 IDs **[real]** | `SEARCH_DONE`, `req_id_search=false` |
| Both columns present | attachment with `REQUEST_ID` and `ATTP Request ID` **[decision]** | to be decided |
| Missing columns | attachment with neither column; similar names **[decision]** | `NO_ATTP_REQUEST_ID_COLUMN` |
| Attachment wins over body | attachment with a column and different IDs in the body | `SEARCH_DONE`, IDs from the attachment only |
| Empty column | header present, no values **[decision]** | to be decided |
| Duplicates | the same ID repeated in the body, and repeated in the attachment column | `SEARCH_DONE`, each ID once, first occurrence order |
| Tool failure | valid input, search tool returns an error | `SEARCH_TOOL_FAILED` |
| Unreadable attachment | corrupted or empty file **[decision]** | to be decided |

## Pass bar
At least 95% of runs pass all assertions. Faithful ID copying (assertion 2) and the `req_id_search` choice (assertion 3) are reported separately, because a wrong value searches the wrong database.

## Open decisions
- The exact DSR ID format (prefixes and digit counts), needed to build the valid and invalid body cases
- **Both columns present:** which one wins, or punch-out?
- **Column name variants, empty column and unreadable attachment:** same open points as in CRSA
