## Ideas \- Dictation

The intent is to have something together to work with an AI agent to write the final PRD and stories to be implemented through Open Spec.

The purpose of this development is to do a certification exercise for my employer. It is called Stage 4 and is mainly intended to evaluate our capability to build agentic solutions. There are workflows, and they are automated workflows. Between two different nodes of two different agents, we should have deterministic guard rules, mainly code, and we'll do deterministic checks under the rules of the agent.

My main ideas:

* We'll build this agentic workflow with Langraph. Every agent will be a node. Some of them will be conditional edges, the ones that can split the flow.  
* We'll need some nodes to implement the guardrails for the deterministic evaluations. Conditional edges would be in order to manage issues in the results  
* It is requested to have a log where we will be logging the cost of each agent: how many tokens, how many input tokens, how many output tokens, which model we use, and how much this call costs. It's also a requirement for our development.

## Implementation rules

LangChain must be used to implement this agentic workflow.

A centric function to invoke the LLM should exist, in order to centralize the logging and keep it homogeneous. The default model should be defined in the .env, bur each call can choose the model. The model for each agent will be defined in env variables.

Promptfoo evals should be implemented for each agent. The prompt for each arent should live in its own folder, alog with its evals. Promptfoo will run there for each prompt. The workflow most load the promet for each agent from their folders at the moment of compiling each workflow.

User router nodes, \`.with\_structured\_output()\` langChain method, and Pydantic schemas to implement them.

## 

## Agents

The workflow is composed by 3 agents:

- Triage Agent (TA)  
- CDR\_Recon\_Support\_Agent (CRSA)  
- DSR\_Recon\_Support\_Agent (DRSA)

The inputs are ServiceNow issues. The workflow triages the issues (TA) and delegate its resolution to another 2 agents (CRSA, DRAS) or Punchout for a human to triage it.

There are 3 working folders:

- issues  
- resolutions to hold the resolution of each issue  
- human-triage to hold the issues that need a human to triage them

The workflow is executed cyclically until the issues folder is empty.

Each issue is represented by folder as INC\<nnnn\>, where nnnn is a unique number for each issue. Inside the folder are 2 files:

- [body.md](http://body.md) with the content if the issue   
- INC\<nnnn\>.xlsx (or any other Excel-compatible file format) with relevant data for the issue. This file is optional

The agents need tools for

- Move the issues folder form location  
- Read the [body.md](http://body.md)  
- Read the INC\<nnnn\>.xlss file  
- Search in the database for the IDs listed in the body or attachments of the issues.  
  - CRSA search by instanceId in the CDR database  
  - DRSA search by requestId or ATTP\_ID in the DSR database

### Triage Agent (TA)

It will 

- Take the next issue in the “issues” folder  
- Add to the state ISSUE \= INC\<nnnn\>  
- Open the [body.md](http://body.md) and read its content  
- If the text refers to CDR then it must  
  - Add to the state APP=CDR, STAGE=COLLECT  
- Else If the text refers to DSR, then it must  
  - Add to the state APP=DSR, STAGE=COLLECT  
- Else  
  - STAGE=HUMAN\_REVIEW

Tools

- Read the content of a folder  
- Open a md file and read its content

### CDR Recon Support Agent (CRSA)

It will

- Grab the issue name from the state  
- Look for the attached file  
- If there is not an attached file then  
  - STAGE=HUMAN\_REVIEW  
- Else  
  - Open the attached file  
  - Look for the column “Instance ID”  
  - If the column doesn’t exist  
    - STAGE=HUMAN\_REVIEW  
  - Else  
    - Retriever all the values from that column and add them to search.txt file  
    - Execute the CDR Search tool (search.txt is the input file)  
      - Read cdr\_not\_found.txt  
      - Read cdr\_found.txt  
    -                                                                                                   

## 

## 

## 

## 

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

