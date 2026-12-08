```mermaid
flowchart TD
    Start([Start]) --> NEXT{"Issues folder<br/>empty?"}
    NEXT -- "Yes" --> End([End])
    NEXT -- "No" --> TA

    TA["Triage Agent (TA)"]
    CRSA["CDR Recon Support Agent (CRSA)"]
    DRSA["DSR Recon Support Agent (DRSA)"]
    RA["Resolution Agent (RA)"]

    HT(["Human Triage (HT)<br/>punch-out: move folder, handoff file"])
    FAILED(["FAILED<br/>automated workflow failure"])
    SOLVED(["SOLVED<br/>folder moved to resolutions"])

    %% TA routing
    TA -- "APP=CDR" --> GR_TA_CDR{"GR: TA to CDR"}
    TA -- "APP=DSR" --> GR_TA_DSR{"GR: TA to DSR"}
    TA -- "Not CDR/DSR" --> GR_HT{"GR: to HT"}

    GR_TA_CDR -- "Pass" --> CRSA
    GR_TA_DSR -- "Pass" --> DRSA
    GR_TA_CDR -- "Fail, retries left" --> TA
    GR_TA_DSR -- "Fail, retries left" --> TA

    %% CRSA outcomes
    CRSA -- "Search done" --> GR_CRSA_RES{"GR: CRSA to RA"}
    CRSA -- "Punch-out reason<br/>(no IDs, no column)" --> GR_HT
    CRSA -- "Tool failed" --> FAILED
    GR_CRSA_RES -- "Pass" --> RA
    GR_CRSA_RES -- "Fail, retries left" --> CRSA

    %% DRSA outcomes
    DRSA -- "Search done" --> GR_DRSA_RES{"GR: DRSA to RA"}
    DRSA -- "Punch-out reason<br/>(no IDs, no column)" --> GR_HT
    DRSA -- "Tool failed" --> FAILED
    GR_DRSA_RES -- "Pass" --> RA
    GR_DRSA_RES -- "Fail, retries left" --> DRSA

    %% Shared punch-out guardrail
    GR_HT -- "Pass" --> HT
    GR_HT -- "Fail" --> FAILED

    %% Resolution
    RA -- "resolution.md + sentinel" --> GR_RA{"GR: RA output<br/>(graded from sentinel)"}
    GR_RA -- "Pass" --> AR{"Adversarial review<br/>of resolution.md"}
    GR_RA -- "Fail, retries left" --> RA
    AR -- "Pass" --> SOLVED
    AR -- "Fail, retries left" --> RA

    %% Retries exhausted
    GR_TA_CDR -- "Fail, retries exhausted" --> FAILED
    GR_TA_DSR -- "Fail, retries exhausted" --> FAILED
    GR_CRSA_RES -- "Fail, retries exhausted" --> FAILED
    GR_DRSA_RES -- "Fail, retries exhausted" --> FAILED
    GR_RA -- "Fail, retries exhausted" --> FAILED
    AR -- "Fail, retries exhausted" --> FAILED

    %% Loop to the next issue
    SOLVED --> NEXT
    HT --> NEXT
    FAILED --> NEXT

    classDef punch fill:#fff3cd,stroke:#b8860b,stroke-width:2px;
    classDef fail fill:#f8d7da,stroke:#a71d2a,stroke-width:2px;
    classDef ok fill:#d4edda,stroke:#1e7e34,stroke-width:2px;
    classDef gr fill:#e2e3f3,stroke:#4b4ba0;
    class HT punch;
    class FAILED fail;
    class SOLVED ok;
    class GR_TA_CDR,GR_TA_DSR,GR_HT,GR_CRSA_RES,GR_DRSA_RES,GR_RA,AR gr;
```
