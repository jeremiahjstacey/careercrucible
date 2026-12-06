# CareerCrucible System Foundation & Entry-Level Architecture (v2)

## Overview

Before any domain workflow runs—whether a job search, a hiring panel, or a post-hire promotion packet—every user passes through **CareerCrucible’s System Foundation (`UC-AU-01`–`06`)** to initialize plain-text YAML state, layer session rules, and enforce privacy or local-execution guardrails.

For early-career applicants lacking traditional full-time history, the **Student / Entry-Level Entry Track (`UC-ST-01`–`04`)** acts as an evidence-translation bridge that converts coursework, labs, hackathons, and club leadership into verified YAML records before entering the standard Candidate Workflow (`UC-CN-02`–`11`).

---

## Implementation Status Visual Legend

| Implementation State | Node Badge | Border Style | Meaning |
| :--- | :---: | :--- | :--- |
| **Fully Implemented** | `[✅ Realized]` | **Solid thick border** (`2.5px`) | Prompt workflow and schema rules exist in the repository today. |
| **Partially Implemented** | `[⚠️ Partial]` | **Dashed border** (`5 5`) | Core schema or adjacent prompt exists, but needs dedicated prompt polish. |
| **Not Implemented** | `[🚧 Backlog]` | **Dotted border** (`2 4`) | Planned use case identified to close workflow gaps; not yet built. |

---

## System Foundation & Student Entry Diagram

```mermaid
flowchart TD
    %% ==========================================
    %% SYSTEM FOUNDATION & ORCHESTRATION LAYER
    %% ==========================================
    subgraph Foundation ["1. System Foundation & Session Orchestration (Application User)"]
        AU_Start(["Application User"])
        UC_AU_01["[⚠️ Partial]<br/>UC-AU-01: Initialize Session & Select Track"]
        UC_AU_02["[🚧 Backlog]<br/>UC-AU-02: Bootstrap Baseline YAML Schemas"]
        UC_AU_03["[✅ Realized]<br/>UC-AU-03: Layer Context Overlays"]
        UC_AU_04["[✅ Realized]<br/>UC-AU-04: Resolve Schema & Rule Conflicts"]
        UC_AU_05["[✅ Realized]<br/>UC-AU-05: Enforce Zero-PII / Air-Gapped Mode"]
        UC_AU_06["[✅ Realized]<br/>UC-AU-06: Export & Persist Session State"]

        AU_Start --> UC_AU_01 --> UC_AU_02 --> UC_AU_03
        UC_AU_03 --> UC_AU_04
        UC_AU_03 --> UC_AU_05
    end

    %% ==========================================
    %% SHARED YAML STATE LAYER
    %% ==========================================
    subgraph YAMLCore ["2. Plain-Text Source of Truth"]
        YAML_Files["1_core_resume.yaml<br/>2_leadership_and_star.yaml<br/>3_narratives_and_profiles.yaml<br/>team_operating_profile.yaml"]
    end

    %% ==========================================
    %% STUDENT / ENTRY-LEVEL TRANSLATION TRACK
    %% ==========================================
    subgraph StudentTrack ["3. Student / Entry-Level Translation Track"]
        ST_Start(["Student / Bootcamp Grad"])
        UC_ST_01["[✅ Realized]<br/>UC-ST-01: Translate Academic & Project Work into YAML"]
        UC_ST_02["[✅ Realized]<br/>UC-ST-02: Convert Coursework & Club Roles into STAR"]
        UC_ST_03["[✅ Realized]<br/>UC-ST-03: Benchmark Skills Against Entry-Level Bars"]
        UC_ST_04["[⚠️ Partial]<br/>UC-ST-04: Identify Portfolio & Capstone Gap Projects"]

        ST_Start --> UC_ST_01 --> UC_ST_02 --> UC_ST_03
        UC_ST_03 -->|"Portfolio Gaps Found"| UC_ST_04
    end

    %% ==========================================
    %% DOMAIN WORKFLOW HANDOFFS
    %% ==========================================
    subgraph DomainHandoffs ["4. Downstream Domain Architectures"]
        DH_Cand["Candidate Workflow<br/>(UC-CN-02 to UC-CN-11)"]
        DH_Hire["Employer Hiring Workflow<br/>(UC-HM-01 to UC-HM-11 & UC-IP-01 to 06)"]
        DH_Post["Post-Hire Growth Loop<br/>(UC-IC-01 to UC-IC-07 & UC-HM-03/07/08)"]
    end

    %% ==========================================
    %% CROSS-LAYER CONNECTIONS
    %% ==========================================
    UC_AU_02 <--> YAML_Files
    UC_AU_04 --> DomainHandoffs
    UC_AU_05 --> DomainHandoffs
    DomainHandoffs -. "Session Artifacts" .-> UC_AU_06
    UC_AU_06 --> YAML_Files

    UC_ST_01 & UC_ST_02 --> YAML_Files
    UC_ST_03 -->|"Ready to Apply"| DH_Cand
    UC_ST_04 --> DH_Cand

    %% ==========================================
    %% STYLING DEFINITIONS
    %% ==========================================
    classDef auRealized fill:#edf2f7,stroke:#2d3748,stroke-width:2.5px,color:#1a202c
    classDef auPartial fill:#edf2f7,stroke:#dd6b20,stroke-width:2.5px,stroke-dasharray: 5 5,color:#1a202c
    classDef auBacklog fill:#edf2f7,stroke:#c53030,stroke-width:2px,stroke-dasharray: 2 4,color:#1a202c
    
    classDef stRealized fill:#e8f1fb,stroke:#2b6cb0,stroke-width:2.5px,color:#1a365d
    classDef stPartial fill:#e8f1fb,stroke:#dd6b20,stroke-width:2.5px,stroke-dasharray: 5 5,color:#1a365d
    
    classDef yamlNode fill:#fefcbf,stroke:#d69e2e,stroke-width:2.5px,color:#744210,font-weight:bold
    classDef handoffNode fill:#e6f4ea,stroke:#2f855a,stroke-width:2px,color:#1c4532
    classDef terminalNode fill:#ffffff,stroke:#718096,stroke-width:2px,color:#2d3748

    classDef auGroup fill:#f7fafc,stroke:#cbd5e0,stroke-width:2px,color:#2d3748
    classDef stGroup fill:#f7fafc,stroke:#90cdf4,stroke-width:2px,color:#2b6cb0
    classDef yamlGroup fill:#fffff0,stroke:#f6e05e,stroke-width:2px,color:#744210
    classDef handoffGroup fill:#f7fafc,stroke:#9ae6b4,stroke-width:2px,color:#2f855a

    class UC_AU_03,UC_AU_04,UC_AU_05,UC_AU_06 auRealized
    class UC_AU_01 auPartial
    class UC_AU_02 auBacklog
    
    class UC_ST_01,UC_ST_02,UC_ST_03 stRealized
    class UC_ST_04 stPartial
    
    class YAML_Files yamlNode
    class DH_Cand,DH_Hire,DH_Post handoffNode
    class AU_Start,ST_Start terminalNode

    class Foundation auGroup
    class StudentTrack stGroup
    class YAMLCore yamlGroup
    class DomainHandoffs handoffGroup
```

---

## How the Foundation & Entry Layers Anchor the Ecosystem

* **Stateless-to-Stateful Persistence (`UC-AU-02` ↔ `UC-AU-06`):** Because AI sessions are stateless, the Application User layer turns plain-text YAML files into a durable memory bank—bootstrapping raw notes at the start and exporting updated STAR telemetry or preferences at session close.
* **Guardrails Before Generation (`UC-AU-04` & `UC-AU-05`):** Before any resume, benchmark, or interview guide is generated, the runtime enforces human-approved conflict resolution (protecting page limits, bullet caps, and title integrity) and Zero-PII / air-gapped execution for sensitive HR or market data.
* **Evidence Translation Without Fabrication (`UC-ST-01`–`04`):** Instead of forcing students into corporate resume templates, the entry-level track maps academic labs, open-source work, and capstone builds into the exact same `1_core_resume.yaml` and `2_leadership_and_star.yaml` schemas used by senior candidates—unlocking the full Candidate Workflow (`UC-CN-02`–`11`).
