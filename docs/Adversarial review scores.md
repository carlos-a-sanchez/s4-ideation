## What it is
The adversarial reviewer scores each criterion (accuracy, consistency, clarity, tone) from 1 to 5. The threshold is the lowest score the code gate accepts. A score below it makes the verdict FAIL, and the issue goes back to RA with the findings. The LLM never decides pass or fail, so this number controls how strict the last check before SOLVED is.

## Why it matters
- **Too high (for example 5 on everything):** LLM scores vary, so a fine resolution gets a 4 on tone now and then. Good resolutions fail, retries rise and cost grows. After `MAX_RETRIES` the issue goes to FAILED, so you lose solved issues.
- **Too low (for example 2):** broken resolutions pass, and the issue goes to SOLVED. That's the costly error, because the requester receives a wrong message.
- The two errors trade against each other. The eval set exists to find the point where both stay under control.

## Decisions inside the threshold
1. **One number or one per criterion.** Accuracy and consistency are factual, so a stricter limit makes sense (for example 5). Tone and clarity are subjective, so they can be looser (for example 4 or 3). I'd start with per-criterion values.
2. **Every score above the limit, or an average.** "All scores at or above the limit" is stricter and can't be fooled by a high tone score hiding a low accuracy score. I'd use "all", because one wrong fact should block the message.
3. **What a score means.** Without definitions, a "4" means different things between runs. The prompt should anchor each level, for example accuracy 5 = every claim matches the facts, 3 = one minor mismatch, 1 = wrong counts or IDs. That makes the scores steadier and the threshold more meaningful.
4. **Hard fail for facts.** Optionally, any score of 3 or less on accuracy fails regardless of the other numbers.

## How to choose the value
Use the reviewer's eval set (12 good resolutions, 18 broken ones):
1. Run it several times (3 runs per case, as in the evals).
2. For each candidate threshold, compute the good-resolution pass rate and the broken-resolution detection rate.
3. Pick the lowest threshold that keeps both at 95% or better, since both bars are in `adversarial-reviewer.md`.
4. If no value reaches both, the problem is the prompt (vague scores) or the model, not the number. Improve the prompt first.
5. Re-run the calibration when the prompt or model changes, because the score distribution shifts.

## Effects beyond the verdict
- Retries and cost: a stricter threshold means more RA rewrites, each with another reviewer call (Sonnet is the pricier model here).
- Monitoring: the average score per criterion and the fail rate are tracked in production, so a drift shows up there.
- Per-guardrail retry limit: the reviewer has its own override (`MAX_RETRIES_GR_ADVERSARIAL`), so you can limit its retries separately.

## Suggested starting point
- Accuracy and consistency at least 5, clarity and tone at least 4.
- Fail if any criterion is below its limit.
- Treat these as provisional until the eval set confirms them.

You can't settle the number in the design phase, because it depends on the real score distribution of the model. I'd mark the todo as "calibrate in the implementation repo with the eval set, starting from these values", with the anchored score definitions in the reviewer prompt as the design deliverable. Want me to add those score anchors to the reviewer prompt and reword the todo?