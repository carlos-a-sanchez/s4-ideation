# Stage 3 evals per agent (design)

One document per LLM agent. Each one defines the cases, the assertions and the pass bar. They are designs only: the implementation repo turns them into Promptfoo configs and test data (`agents/<agent>/promptfoo/`).

- [TA](ta.md)
- [CRSA](crsa.md)
- [DRSA](drsa.md)
- [RA](ra.md)
- [Adversarial reviewer](adversarial-reviewer.md)

## Common rules

- **Case:** one input plus the expected result. A run passes only if all its assertions pass
- **Pass bar:** the pass rate over all runs of the agent must be at least 95%. Each case runs 3 times, so the rate counts runs, not only cases. Cases that pass only sometimes are listed as flaky
- **Model:** the evals use the agent's model (`MODEL_<AGENT>`) unless `EVAL_MODEL_<AGENT>` is set (see `.env.example`)
- **Synthetic first, real later:** the cases below are described by what they test, and their data is invented following the documented patterns. The 95% bar is meant "on real work", so replace or add real (anonymized) tickets, attachments and IDs where marked **[real]**
- **Case IDs:** `<AGENT>-<nn>`, kept stable so results can be compared between versions
- **Regression rule:** every failure found in the workflow evals or in monitoring becomes a new case here
- **Open decisions** that affect cases are marked **[decision]** and also listed at the end of the affected document
