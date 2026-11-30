
## Certification Requirements

**What We Examine** Your ZIP file is examined for five required artifacts. Each artifact is evaluated against specific criteria from the Stage 4 certification framework.

**Workflow Definition** A file describing the multi-step workflow connecting validated Stage 3 agents.

* Multiple Stage 3 agents wired into an end-to-end workflow  
*   
* Handoffs and branching logic documented  
*   
* Every agent passes its Stage 3 quality bar (95%+ on real work)  
*   
* No agents that still require regular manual correction  
* 

**Guardrails** Deterministic validation checks positioned between workflow steps.

* **Adversarial review agents** that challenge prior step outputs  
*   
* **Hooks and sentinel files** for deterministic runtime checks  
*   
* Guardrails sit **between** steps, not inside them  
*   
* Must be automated — human review between steps is Stage 2, not Stage 4  
* 

**Punch-Out Evidence** Documentation of human evacuation points with active bypass testing.

* Explicit human decision points where the workflow must stop for sign-off  
*   
* **Actively tested** — someone attempted to bypass and was blocked  
*   
* Clear separation of "fail workflow" (automated) vs "punch to human" (manual)  
*   
* Punch-out points that exist on paper but were never tested do NOT qualify  
* 

**End-to-End Success Rate** A report showing the end-to-end success rate across the full workflow.

* The **end-to-end number** — not just per-step accuracy  
*   
* Measured across the full workflow, start to finish  
*   
* Trend showing stability or improvement over time  
*   
* If you don't know your end-to-end number, you haven't reached Stage 4  
* 

**Audit Trail** An artifact demonstrating any failure can be traced to its origin step.

* Structured logs identifying which step produced which output  
*   
* Trace a specific failure to its **exact origin step**  
*   
* **Per-step model and token/cost data** — which model, input tokens, output tokens, and cost per step  
*   
* Coverage of all workflow steps, not just some  
* 

A README file (optional) can be included to guide the examination of file structure and workflow configuration.

### What does Stage 4 look like?

Stage 3 taught us the importance of evaluations of our prompts, that we had to start with the end in mind, and be able to measurably assess the quality of outputs from those prompts.  The critical question for Stage 3 was *“When you change a prompt, how do you know you made it better?”*

In Stage 4, we now look to link together multiple Stage 3 prompts into a cohesive workflow definition.  Each of those Stage 3 prompts remain evaluated in their own right, but our Stage 4 workflow now must address how to we handle handoffs between them?  What branching if any is expected in this flow?  This workflow is itself a Stage 3 prompt, and needs to be evaluated individually.

But we also need to address Guardrails, you should be looking to how Adversarial review agents, Hooks & Sentinel files, and other guardrails that work to correct generative AI's natural inclination to slide into chaos.  These guardrails must also be automated, they happen at the points between Stage 3 prompts where previously there would have been in a Human-In-The-Loop.

Your workflow should have proven (aka evaluated) ways to punch out of the sequence of prompts to engage a human.  This should be kept separate from failure scenarios of the prompt, a prompt can fail, but punching out to a human is instead raising up for human interaction a decision which should not be left to an AI alone.

In Stage 3 we measured success of a single prompt, seeking something that was successful 95% of the time.  Now we raise our monitoring game, we measure success of the whole workflow, showing a clear pattern of successful resolution.  This might be logs from your IDE, logs from a custom harness, or logs from the workflow itself but we need monitoring.

Finally, we need the audit trail, in that logging or elsewhere we need to be able to answer the question *“In a workflow of prompts, which produced which output, how many input tokens and output tokens were involved, what is the real cost of that step?”* – This is the fundamental question, the traceability that true workflows have always required be their generative AI, or large distributed systems.

 

#### How much time is involved?

In watching the certifications for Stage 3 come through the system, I've seen some people submit small easy single steps and that is entirely appropriate.  But as you can see from the above, this Stage requires you to have made that a regular practice, and then to have begun to wire these together.  We expect most people will be a few months into practicing Stage 3 practices regularly before they achieve Stage 4\.  Devlin's statistical analysis of teams that have been doing this work previously shows that a single Stage 3 workflow might take as much as 18 hours to reach true maturity, getting it consistent and be done with the early rounds of change.  Stage 4 requires multiple of those prompts, and so tends towards 172 hours of effort to get settled in and correct. 

