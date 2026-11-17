```mermaid
flowchart TD
    Start([Start]) --> TA

    subgraph TA_G["Triage Agent (TA)"]
        TA["TA"]
    end

    subgraph GR_CRSA_G["TA to CDR Gardrail"]
        GR_CRSA["GR"] --> F_CRSA{"Success"}
    end

    subgraph GR_DRSA_G["TA to DSR Gardrail"]
        GR_DRSA["GR"] --> F_DRSA{"Success"}
    end

    subgraph GR_HT_G["TA to HT Gardrail"]
        GR_HT["GR"] --> F_HT{"Success"}
    end

    TA --> GR_CRSA
    TA --> GR_DRSA
    TA --> GR_HT

    F_CRSA -- "Fail" --> TA
    F_DRSA -- "Fail" --> TA
    F_HT -- "Fail" --> TA

    F_CRSA -- "Success" --> CRSA
    F_DRSA -- "Success" --> DRSA
    F_HT -- "Success" --> HT

    subgraph CRSA_G["CDR_Recon_Support_Agent (CRSA)"]
        CRSA["CRSA"]
    end

    subgraph DRSA_G["DSR_Recon_Support_Agent (DRSA)"]
        DRSA["DRSA"]
    end

    subgraph HT_G["Human_Triage (HT)"]
        HT["HT"]
    end

    subgraph RES_G["Resolution"]
        RES["Resolution"]
    end

    subgraph GR_RES_G["DRSA to Res Gardrail"]
        GR_RES["GR"] --> F_RES{"Success"}
    end

    DRSA --> GR_RES
    F_RES -- "Success" --> RES
    F_RES -- "Fail" --> DRSA

    subgraph GR_RES_C_G["CRSA to Res Gardrail"]
        GR_RES_C["GR"] --> F_RES_C{"Success"}
    end

    CRSA --> GR_RES_C
    F_RES_C -- "Success" --> RES
    F_RES_C -- "Fail" --> CRSA
```
