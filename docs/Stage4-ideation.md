## Ideas \- Dictation

The intent is to have something together to work with an AI agent to write the final PRD and stories to be implemented through Open Spec.

The purpose of this development is to do a certification exercise for my employer. It is called Stage 4 and is mainly intended to evaluate our capability to build agentic solutions. There are workflows, and they are automated workflows. Between two different nodes of two different agents, we should have deterministic guard rules, mainly code, and we'll do deterministic checks under the rules of the agent.

My main ideas:

* We'll build this agentic workflow with LangGraph. Every agent will be a node. Some of them will be conditional edges, the ones that can split the flow.  
* We'll need some nodes to implement the guardrails for the deterministic evaluations. Conditional edges would be in order to manage issues in the results  
* It is requested to have a log where we will be logging the cost of each agent: how many tokens, how many input tokens, how many output tokens, which model we use, and how much this call costs. It's also a requirement for our development.

## Implementation rules

LangChain must be used to implement this agentic workflow.

A centric function to invoke the LLM should exist, in order to centralize the logging and keep it homogeneous. The default model should be defined in the .env, but each call can choose the model. The model for each agent will be defined in env variables.

Promptfoo evals should be implemented for each agent. The prompt for each agent should live in its own folder, along with its evals. Promptfoo will run there for each prompt. The workflow must load the prompt for each agent from their folders at the moment of compiling each workflow.

Use router nodes, \`.with\_structured\_output()\` langChain method, and Pydantic schemas to implement them.

## 

## Agents

The workflow is composed by 4 agents:

- Triage Agent (TA)  
- CDR Recon Support Agent (CRSA)  
- DSR Recon Support Agent (DRSA)
- Resolution Agent (RA)

and 3 terminal nodes (not agents, no LLM involved): Human Triage (HT), FAILED and SOLVED. See `workflow-diagram.md`.

Node types:

| Node | Type | Role of the LLM |
|---|---|---|
| TA | LLM agent | Classifies the issue (CDR / DSR / other) with a structured output |
| CRSA | LLM agent + tools | Drives the tools. The file, column and search checks are done by the tools (deterministic code) |
| DRSA | LLM agent + tools | Extracts IDs from the body when there is no attachment. The rest is done by the tools |
| RA | LLM agent + tools | Writes `resolution.md` from the selected template |
| Guardrails | Code (plus at least one adversarial review agent) | See "Guardrails" |
| HT, FAILED, SOLVED | Code | None |

State contract (written by the node in brackets):

- `ISSUE`, `APP`, `STAGE`, `LAST_STAGE`, `STAGE_REASON` [all nodes]
- `REQ_ID_SEARCH` [DRSA]. Defaults to `false`, and is ignored when `APP=CDR`
- `SEARCH_COUNT`: number of IDs in `search.txt` [CRSA, DRSA]
- `IDs_FOUND`, `IDs_NOT_FOUND`: quantities [CRSA, DRSA]
- `FOUND_PATH`, `NOT_FOUND_PATH`: paths to `found.txt` and `not_found.txt` inside the issue folder [CRSA, DRSA]

The inputs are ServiceNow issues. The workflow triages the issues (TA) and delegate its resolution to another 2 agents (CRSA, DRSA) or Punch-out (HT) for a human to triage it.

There are 4 working folders:

- issues  
- resolutions: It holds the resolution of each issue  
- human-triage: Contains the issues that need a human to decide (punch-out)
- failed: Contains the issues whose processing failed in an automated way (tool failure, guardrail retries exhausted)

Only the terminal nodes (HT, FAILED, SOLVED) move issue folders to `human-triage`, `failed` and `resolutions`. Agents never move folders to those locations: they only set `STAGE`, `LAST_STAGE` and `STAGE_REASON` in the state and the graph routes the issue.

The workflow is executed cyclically until the issues folder is empty: after HT, FAILED or SOLVED the workflow goes back to take the next issue.

Every transition between nodes goes through a guardrail node (see "Guardrails"). A guardrail failure sends the issue back to the originating agent while retries are left (`MAX_RETRIES`, defined in the .env); when the retries are exhausted the issue goes to FAILED.

Punch-out (HT) and failure (FAILED) are different things: a failure is an automated outcome of the workflow, a punch-out is a decision that must not be left to an AI.

Each issue is represented by folder as INC\<nnnn\>, where nnnn is a unique number for each issue. Inside the folder are 2 files:

- [body.md](http://body.md) with the content if the issue   
- INC\<nnnn\>.xlsx (or any other Excel-compatible file format) with relevant data for the issue. This file is optional

The agents need tools for

- Read the [body.md](http://body.md)  
- Read the INC\<nnnn\>.xlsx file  
- Search in the database for the IDs listed in the body or attachments of the issues.  
  - CRSA search by Instance ID (`Instance ID` column) in the CDR database  
  - DRSA search by Request ID (`REQUEST_ID` column, `REQ_ID_SEARCH=true`) or by ATTP ID (`ATTP Request ID` column, `REQ_ID_SEARCH=false`) in the DSR database

### Triage Agent (TA)

It shall: 

- Take the next issue in the “issues” folder  
- Add to the state `ISSUE = INC<nnnn>`  
- Open the [body.md](http://body.md) and read its content  
- If the text refers to both CDR and DSR (very unlikely), then it must  
  - Add to the state `STAGE=HUMAN_REVIEW, LAST_STAGE=TRIAGE, STAGE_REASON=AMBIGUOUS_CDR_DSR`  
- Else if the text refers to CDR then it must  
  - Add to the state `APP=CDR, STAGE=COLLECT, LAST_STAGE=TRIAGE`  
- Else If the text refers to DSR, then it must  
  - Add to the state `APP=DSR, STAGE=COLLECT, LAST_STAGE=TRIAGE`  
- Else  
  - Add to the state `STAGE=HUMAN_REVIEW, LAST_STAGE=TRIAGE, STAGE_REASON=NON_CDR_DSR_RECON_ISSUE`  
- The router (conditional edge) sends the issue to the CDR guardrail, the DSR guardrail or the HT guardrail, based on the state

#### Tools

- Read the content of a folder  
- Open a md file and read its content

### CDR Recon Support Agent (CRSA)

It shall:

- Grab the issue name from the state  
- Look for the attached file  
- If there is not an attached file then 
  - The agent shall evaluate body.md to find out if it mentions some IDs. The IDs are like `AD45BED8DA2C1FE193C04FDB6CA42418`, `6124BEFECA941FE193C0522B081C9A9E`, `6DC9955F3CD41FD193BD38ADDE4592B1`, `F31206C229CF1FD19AE44FF4F917B7CC`, etc.
  - if there are no IDs in the body
    - Set next values in the state: `STAGE=HUMAN_REVIEW, LAST_STAGE=COLLECT, STAGE_REASON=NO_CDR_IDS`  
    - Return (the graph routes the issue to HT)
  - else
    - Extract the IDs from the body and add them to search.txt file, set state with `SEARCH_COUNT={number of IDs}`

- Else  
  - Open the attached file  
  - Look for the column “Instance ID”  
  - If the column doesn’t exist  
    - Set next values in the state: `STAGE=HUMAN_REVIEW, LAST_STAGE=COLLECT, STAGE_REASON=NO_INSTANCE_ID_COLUMN`  
    - Return (the graph routes the issue to HT)  
  - Else  
    - Retrieve all the values from that column and add them to search.txt file, set state with `SEARCH_COUNT={number of IDs}`

Once `search.txt` is ready (from the body or from the attachment):

- Execute the CDR Search tool (search.txt is the input file)
  - if the tool fails 
    - Set next values in the state: `STAGE=FAILED, LAST_STAGE=COLLECT, STAGE_REASON=CDR_SEARCH_TOOL_FAILED`  
    - Return (the graph routes the issue to FAILED)  
  - else 
    - Read `not_found.txt`, set state with `IDs_NOT_FOUND={The quantity of ids not found, accordingly to the file}` and `NOT_FOUND_PATH`  
    - Read `found.txt`, set state with `IDs_FOUND={The quantity of ids found, accordingly to the file}` and `FOUND_PATH`  
    - Set next values in the state: `STAGE=RESOLUTION, LAST_STAGE=COLLECT, STAGE_REASON=CDR_SEARCH_TOOL_WORKED`  
    - Return

#### Tools

- Read the content of a folder  
- Open a md file and read its content
- Open and read the content of xlsx files
- Search Ids in the cdr database 
  - The tool will search the data in cdr_db.csv file, the file only contains one column with the valid IDs

### DSR Recon Support Agent (DRSA)

It shall:

- Grab the issue name from the state  
- Look for the attached file  
- If there is not an attached file then  
  - The agent shall evaluate body.md to find out if it mentions some IDs. The IDs are like `RCT131000000843627`, `RCV131000000843627`, `SHP131000000843627SHIP1`, etc. 
  - if there are no IDs in the body
    - Set next values in the state: `STAGE=HUMAN_REVIEW, LAST_STAGE=COLLECT, STAGE_REASON=NO_DSR_IDS`  
    - Return (the graph routes the issue to HT)
  - else  
    - Extract the IDs from the body and add them to search.txt file, set state with `SEARCH_COUNT={number of IDs}`  
    - Set next values in the state: `REQ_ID_SEARCH=true` (Only request IDs are placed in the body, `ATTP Request ID` never are placed in the body of the issue) 

- Else  
  - Open the attached file  
  - Look for the column `ATTP Request ID` or `REQUEST_ID` 
  - If the column doesn’t exist  
    - Set next values in the state: `STAGE=HUMAN_REVIEW, LAST_STAGE=COLLECT, STAGE_REASON=NO_ATTP_REQUEST_ID_COLUMN`  
    - Return (the graph routes the issue to HT)  
  - Else  
    - Retrieve all the values from that column and add them to search.txt file, set state with `SEARCH_COUNT={number of IDs}`  
    - if the column present is `REQUEST_ID` set next values in the state: `REQ_ID_SEARCH=true` 
    - else (column `ATTP Request ID`) set next values in the state: `REQ_ID_SEARCH=false` 

Once `search.txt` is ready (from the body or from the attachment):

- Execute the DSR Search tool (search.txt is the input file, pass `REQ_ID_SEARCH` as a parameter)
  - if the tool fails 
    - Set next values in the state: `STAGE=FAILED, LAST_STAGE=COLLECT, STAGE_REASON=DSR_SEARCH_TOOL_FAILED`  
    - Return (the graph routes the issue to FAILED)  
  - else 
    - Read `not_found.txt`, set state with `IDs_NOT_FOUND={The quantity of ids not found, accordingly to the file}` and `NOT_FOUND_PATH`  
    - Read `found.txt`, set state with `IDs_FOUND={The quantity of ids found, accordingly to the file}` and `FOUND_PATH`  
    - Set next values in the state: `STAGE=RESOLUTION, LAST_STAGE=COLLECT, STAGE_REASON=DSR_SEARCH_TOOL_WORKED`  
    - Return

#### Tools

- Read the content of a folder  
- Open a md file and read its content
- Open and read the content of xlsx files
- Search Ids in the dsr database 
  - The tool will search the data in `dsr_req_id.csv` (`REQ_ID_SEARCH=true`) or `dsr_db.csv` (`REQ_ID_SEARCH=false`) file. The files only contains one column with the valid IDs

### Resolution Agent (RA)

It shall:

- Grab the below values from the state:
  - `IDs_NOT_FOUND`
  - `IDs_FOUND`
  - `NOT_FOUND_PATH`
  - `APP`
  - `STAGE_REASON`
  - `REQ_ID_SEARCH` (only relevant when `APP=DSR`)
- Based in the app, the quantity of IDs_NOT_FOUND, and the value of `REQ_ID_SEARCH`, creates a resolution.md in the issue folder:
  - if `IDs_NOT_FOUND` is greater than 5, the `NOT_FOUND_PATH` file will be copied to a file named as `<issue>_ids_not_found.csv`, to be attached to the resolution

  - If `APP` is `CDR`
    - if `IDs_NOT_FOUND` is greater than 5 
      - use the cdr_more_than_5.md template to write a resolution text, mentioning the complete list of values is in the attached file
    - else 
      - use the cdr_less_than_6.md template to write a resolution text, including the list of IDs not found (read from `NOT_FOUND_PATH`) in the text
  else 
    - if `REQ_ID_SEARCH` is true
      - if `IDs_NOT_FOUND` is greater than 5 
        - use the dsr_req_id_more_than_5.md template to write a resolution text, mentioning the complete list of values is in the attached file
      - else 
        - use the dsr_req_id_less_than_6.md template to write a resolution text, including the list of IDs not found (read from `NOT_FOUND_PATH`) in the text
    - else 
      - if `IDs_NOT_FOUND` is greater than 5 
        - use the dsr_more_than_5.md template to write a resolution text, mentioning the complete list of values is in the attached file
      - else 
        - use the dsr_less_than_6.md template to write a resolution text, including the list of IDs not found (read from `NOT_FOUND_PATH`) in the text
  
  Set next values in the state: `STAGE=SOLVED, LAST_STAGE=RESOLUTION, STAGE_REASON=SOLVED`  
  (after the RA guardrail passes, the SOLVED node moves the issue folder to the “resolutions” folder)


#### Tools

- Read resolution template files (markdown files) from the resolutions_templates path
- Read a text file (`not_found.txt`)
- Write `resolution.md` in the issue folder
- Copy `not_found.txt` to `<issue>_ids_not_found.csv`

## Terminal nodes

These are plain code nodes (no LLM, no prompt). Each one logs its execution in the audit log (zero tokens and cost).

### Human Triage (HT) - punch-out

Reached only through the "to HT" guardrail. It shall:

- Grab `ISSUE`, `LAST_STAGE` and `STAGE_REASON` from the state
- Move the issue folder to the “human-triage” folder
- Write `handoff.md` in the issue folder with: reason, originating step, run id and the decision the human must make
- Write the sentinel file `PUNCHED_OUT` in the issue folder
- Set `STAGE=HUMAN_REVIEW`
- Go back to take the next issue

HT never resumes automatically. Only a human can put the issue back in the “issues” folder. The guardrails must block any attempt to route an issue with the `PUNCHED_OUT` sentinel to another node (this is what the bypass tests will exercise).

HT is used only for cases that need a human decision: `NON_CDR_DSR_RECON_ISSUE`, `AMBIGUOUS_CDR_DSR`, `NO_CDR_IDS`, `NO_INSTANCE_ID_COLUMN`, `NO_DSR_IDS`, `NO_ATTP_REQUEST_ID_COLUMN`.

### FAILED

Reached when a tool fails (`CDR_SEARCH_TOOL_FAILED`, `DSR_SEARCH_TOOL_FAILED`), when the "to HT" guardrail fails, or when the retries of any guardrail are exhausted. It shall:

- Move the issue folder to the “failed” folder
- Write `failure.md` in the issue folder with: reason, originating step, last guardrail verdict and run id
- Write the sentinel file `FAILED` in the issue folder
- Set `STAGE=FAILED`
- Go back to take the next issue

### SOLVED

Reached after the RA guardrail passes. It shall move the issue folder to the “resolutions” folder, set `STAGE=SOLVED` and go back to take the next issue.

## Guardrails

Guardrails are separate nodes placed between the steps, never inside an agent. They are automated, no human in the loop. Each one returns Pass or Fail (with a reason), and the verdict is logged. To be defined in detail, the initial proposal is:

- TA to CDR / TA to DSR: `ISSUE` and `APP` are set, `STAGE=COLLECT`, `body.md` exists
- TA to HT / CRSA to HT / DRSA to HT (shared): `STAGE_REASON` is one of the punch-out reasons, `LAST_STAGE` is set
- CRSA to RA / DRSA to RA: `search.txt`, `found.txt` and `not_found.txt` exist, and `IDs_FOUND + IDs_NOT_FOUND` equals the number of IDs in `search.txt`
- RA output: `resolution.md` exists, no template placeholder left, all not-found IDs mentioned (or the attached csv exists), the right template was used
- At least one adversarial review agent (for example for the TA routing decision or the `resolution.md` text), with its own Promptfoo evals
- Sentinel files (`PUNCHED_OUT`, `FAILED`) checked before routing


