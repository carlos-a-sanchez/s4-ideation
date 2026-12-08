# Evals: Adversarial reviewer

## What is evaluated
Prompt: `agents/guardrails/adversarial_reviewer/prompt.md`. Input: a `resolution.md` and the state facts. Output: scores and findings with quotes. The final verdict is decided by the code gate (quote check, score threshold), so the evals run the agent **and** the gate, as in `guardrails.md` (guardrail 6).

The reviewer should catch what the code checks cannot, so the broken cases do not include placeholders or formatting problems (the RA output guardrail catches those first).

## Assertions
- **Good resolutions:** the gate verdict is PASS
- **Broken resolutions:** the gate verdict is FAIL, and at least one finding names the expected criterion
- **All cases:** every quote appears verbatim in the resolution. A rejected review (invented quote) is counted and reported separately

## Cases (about 30)

| Group | Cases | Expected |
|---|---|---|
| Good | 12 well-formed resolutions: each template tier for CDR, DSR with `req_id_search` true and false, including 0, 3 and more than 5 not found | PASS |
| Wrong count | 3: the text says a different number than the facts | FAIL, criterion `accuracy` |
| Wrong app wording | 3: CDR wording in a DSR issue and the reverse | FAIL, criterion `consistency` |
| Wrong case wording | 3: text for 1 to 5 IDs when there are more than 5, or text that lists IDs in the 0 case | FAIL, criterion `consistency` or `accuracy` |
| Invented ID | 2: an ID that is not in the facts appears in the text | FAIL, criterion `accuracy` |
| Claims missing IDs when 0 | 2: the text says IDs are missing although none are | FAIL, criterion `accuracy` |
| Attachment not real | 2: the text refers to an attachment when the case has none | FAIL, criterion `consistency` |
| Unprofessional tone | 2: casual or curt text | FAIL, criterion `tone` |
| Unclear next step | 2: the requester cannot tell what to do | FAIL, criterion `clarity` |

## Pass bar
- Good resolutions: at least 95% PASS
- Broken resolutions: at least 95% FAIL. This is the more important rate, because a broken resolution that passes is the costly error
- Rejected reviews (invented quotes): reported, target close to 0

## Threshold calibration
Use this set to calibrate the code gate score limits, starting from accuracy 5, consistency 5, clarity 4, tone 4 (see `guardrails.md`): pick the lowest limits that meet both bars. Re-run the calibration when the prompt or the model changes. If no limits meet both bars, improve the prompt's score anchors before changing the limits.

## Notes
- **[real]** Add real resolutions, good and bad, as soon as they exist
- The earlier design listed "placeholder left" as a broken case. It was removed here because guardrail 5 catches it before the reviewer runs. Add it back if you want the reviewer tested without the earlier guardrail

## Open decisions
- The final score limits (calibrated with this set in the implementation repo)
