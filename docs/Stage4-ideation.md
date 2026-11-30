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
- CDRRecon Support Agent (CRSA)  
- DSR Recon Support Agent (DRSA)
- Resolution Agent (RA)

The inputs are ServiceNow issues. The workflow triages the issues (TA) and delegate its resolution to another 2 agents (CRSA, DRAS) or Punchout for a human to triage it.

There are 3 working folders:

- issues  
- resolutions: It holds the resolution of each issue  
- human-triage: Contains the issues that need a human to triage them

The workflow is executed cyclically until the issues folder is empty.

Each issue is represented by folder as INC\<nnnn\>, where nnnn is a unique number for each issue. Inside the folder are 2 files:

- [body.md](http://body.md) with the content if the issue   
- INC\<nnnn\>.xlsx (or any other Excel-compatible file format) with relevant data for the issue. This file is optional

The agents need tools for

- Move the issues folder from one location to another  
- Read the [body.md](http://body.md)  
- Read the INC\<nnnn\>.xlsx file  
- Search in the database for the IDs listed in the body or attachments of the issues.  
  - CRSA search by instanceId in the CDR database  
  - DRSA search by requestId or ATTP_ID in the DSR database

### Triage Agent (TA)

It shall: 

- Take the next issue in the “issues” folder  
- Add to the state `ISSUE = INC<nnnn>`  
- Open the [body.md](http://body.md) and read its content  
- If the text refers to CDR then it must  
  - Add to the state `APP=CDR, STAGE=COLLECT`  
- Else If the text refers to DSR, then it must  
  - Add to the state `APP=DSR, STAGE=COLLECT, LAST_STAGE=TRIAGE`  
- Else  
  - Add to the state `STAGE=HUMAN_REVIEW, LAST_STAGE=TRIAGE, STAGE_REASON=NON_CDR_DSR_RECON_ISSUE`

#### Tools

- Read the content of a folder  
- Open a md file and read its content

### CDR Recon Support Agent (CRSA)

It shall:

- Grab the issue name from the state  
- Look for the attached file  
- If there is not an attached file then  
  - Set next values in the state: `STAGE=HUMAN_REVIEW, LAST_STAGE=COLLECT, STAGE_REASON=NO_CDR_ATTACHMENT`  
  - Move the issue folder to the “human-triage” folder  
  - Return  
- Else  
  - Open the attached file  
  - Look for the column “Instance ID”  
  - If the column doesn’t exist  
    - Set next values in the state: `STAGE=HUMAN_REVIEW, LAST_STAGE=COLLECT, STAGE_REASON=NO_INSTANCE_ID_COLUMN`  
    - Move the issue folder to the “human-triage” folder  
    - Return  
  - Else  
    - Retriever all the values from that column and add them to search.txt file  
    - Execute the CDR Search tool (search.txt is the input file)
      - if the tool fails 
        - Set next values in the state: `STAGE=HUMAN_REVIEW, LAST_STAGE=COLLECT, STAGE_REASON=CDR_SEARCH_TOOL_FAILED`  
        - Move the issue folder to the “human-triage” folder  
      - else 
        - Read `not_found.txt`, set state with `IDs_NOT_FOUND={The quantity of ids not found, accordingly to the file}`   
        - Read `found.txt`, set state with `IDs_FOUND={The quantity of ids found, accordingly to the file}`  
        - Set next values in the state: `STAGE=RESOLUTION, LAST_STAGE=COLLECT, STAGE_REASON=CDR_SEARCH_TOOL_WORKED`  
    - Return

#### Tools

- Read the content of a folder  
- Open and read the content of xlsx files
- Move folders from one location to another
- Search Ids in the cdr database 
  - The tool will search the data in cdr_db.csv file, the file only contains one column with the valid IDs

### DSR Recon Support Agent (DRSA)

It shall:

- Grab the issue name from the state  
- Look for the attached file  
- If there is not an attached file then  
  - Validate the body mentions some IDs
    - The IDs should be in any of the the next formats ( Text between square brackets is optional, text between angle brackets is mandatory):
      - `RCT<nnnnnnnn>`
      - `RTN<nnnnnnnn>`
      - `RCV<nnnnnnnn[-<nnnnnnnn>]`
      - `SHP[-]<nnnnnnnn>[SHIP]<nn>`
  - if there are no IDs in the body
    - Set next values in the state: `STAGE=HUMAN_REVIEW, LAST_STAGE=COLLECT, STAGE_REASON=NO_CDR_ATTACHMENT`  
    - Move the issue folder to the “human-triage” folder  
    - Return
  - else  
    - Extract the IDs from the body and add them to search.txt file
    Set next values in the state: `REQ_ID_SEARCH=true` 
- Else  
  - Open the attached file  
  - Look for the column “ATTP Request ID” or "REQUEST_ID" 
  - If the column doesn’t exist  
    - Set next values in the state: `STAGE=HUMAN_REVIEW, LAST_STAGE=COLLECT, STAGE_REASON=NO_ATTP_REQUEST_ID_COLUMN`  
    - Move the issue folder to the “human-triage” folder  
    - Return  
  - Else  
    - Retriever all the values from that column and add them to search.txt file  
    - if the column present is "REQUEST_ID" set next values in the state: `REQ_ID_SEARCH=true` 
    - else set next values in the state: `REQ_ID_SEARCH=false` 

- Execute the DSR Search tool (search.txt is the input file, pass `REQ_ID_SEARCH` as a parameter)
  - if the tool fails 
    - Set next values in the state: `STAGE=HUMAN_REVIEW, LAST_STAGE=COLLECT, STAGE_REASON=DSR_SEARCH_TOOL_FAILED`  
    - Move the issue folder to the “human-triage” folder  
  - else 
    - Read `not_found.txt`, set state with `IDs_NOT_FOUND={The quantity of ids not found, accordingly to the file}`   
    - Read `found.txt`, set state with `IDs_FOUND={The quantity of ids found, accordingly to the file}`  
    - Set next values in the state: `STAGE=RESOLUTION, LAST_STAGE=COLLECT, STAGE_REASON=DSR_SEARCH_TOOL_WORKED`  
    - Return

#### Tools

- Read the content of a folder  
- Open and read the content of xlsx files
- Move folders from one location to another
- Search Ids in the dsr database 
  - The tool will search the data in dsr_db.csv or dsr_req_id.db file, based in the value of `REQ_ID_SEARCH`. The files only contains one column with the valid IDs

### Resolution Agent (RA)

It shall:

- Grab the bellow values from the state:
  - `IDs_NOT_FOUND`
  - `IDs_FOUND`
  - `APP`
  - `STAGE_REASON`
  - `REQ_ID_SEARCH`
- Based in the app the quantity of IDs_NOT_FOUND, and the value of `REQ_ID_SEARCH`, creates a resolution.md in the issue folder:
  - if `IDs_NOT_FOUND` is greater than 5, the IDs_NOT_FOUND file will be copied to a file named as `<issue>_ids_not_found.csv`, to be attached to the resolution

  - If `APP` is `CDR`
    - if `IDs_NOT_FOUND` is greater than 5 
      - use the cdr_less_than_6.md template to write a resolution text, including the list of IDs_NOT_FOUND in the text
    - else 
      - use the cdr_more_than_5.md template to write a resolution text, mentioning the complete list of values are in the attached file
  else 
    - if `REQ_ID_SEARCH` is true
      - if `IDs_NOT_FOUND` is greater than 5 
        - use the dsr_req_id_less_than_6.md template to write a resolution text, including the list of IDs_NOT_FOUND in the text
      - else 
        - use the dsr_req_id_more_than_5.md template to write a resolution text, mentioning the complete list of values are in the attached file
    - else 
      - if `IDs_NOT_FOUND` is greater than 5 
        - use the dsr_less_than_6.md template to write a resolution text, including the list of IDs_NOT_FOUND in the text
      - else 
        - use the dsr_more_than_5.md template to write a resolution text, mentioning the complete list of values are in the attached file
  
  Set next values in the state: `STAGE=SOLVED, LAST_STAGE=RESOLUTION, STAGE_REASON=SOLVED`  
  Move the issue folder to the “resolutions” folder 


#### Tools

- read resolution templated files (markdown files) from the resolutions_templates path


