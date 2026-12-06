# CareerCrucible Post-Hire Growth & Internal Promotion Architecture (v2)

## Overview

Hiring is only the midpoint of CareerCrucible’s plain-text YAML lifecycle. Once a candidate accepts an offer and transitions into an **Employee / Individual Contributor (`employee.md`)**, the same YAML schemas (`1_core_resume.yaml`, `2_leadership_and_star.yaml`, and `3_narratives_and_profiles.yaml`) interlock with the **Hiring Manager’s (`hiring_manager.md`)** team operating profile to accelerate onboarding, prevent single-point-of-failure skill silos, support internal squad mobility, and ground performance reviews or promotions in verifiable proof.

---

## Implementation Status Visual Legend

| Implementation State | Node Badge | Border Style | Meaning |
| :--- | :---: | :--- | :--- |
| **Fully Implemented** | `[✅ Realized]` | **Solid thick border** (`2.5px`) | Prompt workflow and schema rules exist in the repository today. |
| **Partially Implemented** | `[⚠️ Partial]` | **Dashed border** (`5 5`) | Core schema or adjacent prompt exists, but needs dedicated prompt polish. |
| **Not Implemented** | `[🚧 Backlog]` | **Dotted border** (`2 4`) | Planned use case identified to close workflow gaps; not yet built. |

---

## Post-Hire Growth & Internal Promotion Loop Diagram

```mermaid
flowchart TD
    %% ==========================================
    %% EMPLOYEE / IC GROWTH TRACK
    %% ==========================================
    subgraph EmployeeSide ["Employee / Individual Contributor (Post-Hire Growth)"]
        IC_Start(["Hired & Onboarded"])
        UC_IC_01["[✅ Realized]<br/>UC-IC-01: Generate Personal 'How to Work With Me' Bio"]
        UC_IC_02["[⚠️ Partial]<br/>UC-IC-02: Log Ongoing Project Metrics & STAR Telemetry"]
        UC_IC_03["[✅ Realized]<br/>UC-IC-03: Audit Personal Scope Against Next-Level Ladder"]
        UC_IC_04["[🚧 Backlog]<br/>UC-IC-04: Build Individual Development Plan (IDP) Syllabus"]
        UC_IC_05["[✅ Realized]<br/>UC-IC-05: Compile Performance Review Self-Assessment"]
        UC_IC_06["[✅ Realized]<br/>UC-IC-06: Assemble Evidence-Backed Promotion Packet"]
        UC_IC_07["[🚧 Backlog]<br/>UC-IC-07: Run Internal Mobility / Lateral Squad Fit Audit"]

        IC_Start --> UC_IC_01 --> UC_IC_02 --> UC_IC_03
        UC_IC_03 -->|"Scope Gaps Found"| UC_IC_04 --> UC_IC_05
        UC_IC_03 -->|"Operating at Next Level"| UC_IC_06
        UC_IC_03 -->|"Exploring Lateral Move"| UC_IC_07
        UC_IC_05 --> UC_IC_06
        UC_IC_06 -. "Continuous Telemetry Loop" .-> UC_IC_02
    end

    %% ==========================================
    %% SHARED YAML TELEMETRY LAYER
    %% ==========================================
    subgraph SharedYAML ["Shared Plain-Text Telemetry"]
        YAML_IC["1_core_resume.yaml &<br/>2_leadership_and_star.yaml"]
        YAML_Team["team_operating_profile.yaml &<br/>Role Ladders"]
    end

    %% ==========================================
    %% HIRING MANAGER / TEAM LEAD TRACK
    %% ==========================================
    subgraph ManagerSide ["Hiring Manager / Team Lead (Org Health & Calibration)"]
        HM_Start(["Team Lead / Role Owner"])
        UC_HM_01["[✅ Realized]<br/>UC-HM-01: Maintain Team Operating Profile"]
        UC_HM_08["[✅ Realized]<br/>UC-HM-08: Publish 'How to Work With Me' Team Charter"]
        UC_HM_07["[✅ Realized]<br/>UC-HM-07: Run Squad Bus-Factor Audit"]
        UC_HM_03["[✅ Realized]<br/>UC-HM-03: Audit Role Evolution & Scope Drift"]

        HM_Start --> UC_HM_01
        UC_HM_01 --> UC_HM_08
        UC_HM_01 --> UC_HM_07
        UC_HM_01 --> UC_HM_03
    end

    %% ==========================================
    %% CROSS-ACTOR ALIGNMENT BRIDGES
    %% ==========================================
    UC_IC_01 <--> |"Align Working Norms"| UC_HM_08
    UC_IC_02 --> YAML_IC
    YAML_IC --> UC_HM_07
    YAML_IC --> UC_HM_03
    YAML_Team <--> UC_IC_03
    YAML_Team <-->|"Target Squad Profile"| UC_IC_07
    UC_IC_04 <--> |"1:1 Stretch Assignments & Cross-Training"| UC_HM_07
    UC_IC_06 <--> |"Promotion Calibration & Level Alignment"| UC_HM_03

    %% ==========================================
    %% STYLING DEFINITIONS
    %% ==========================================
    classDef icRealized fill:#e8f1fb,stroke:#2b6cb0,stroke-width:2.5px,color:#1a365d
    classDef icPartial fill:#e8f1fb,stroke:#dd6b20,stroke-width:2.5px,stroke-dasharray: 5 5,color:#1a365d
    classDef icBacklog fill:#e8f1fb,stroke:#c53030,stroke-width:2px,stroke-dasharray: 2 4,color:#1a365d
    
    classDef hmRealized fill:#e6f4ea,stroke:#2f855a,stroke-width:2.5px,color:#1c4532
    classDef yamlNode fill:#fefcbf,stroke:#d69e2e,stroke-width:2.5px,color:#744210,font-weight:bold
    classDef terminalNode fill:#edf2f7,stroke:#4a5568,stroke-width:2px,color:#1a202c

    classDef icGroup fill:#f7fafc,stroke:#90cdf4,stroke-width:2px,color:#2b6cb0
    classDef hmGroup fill:#f7fafc,stroke:#9ae6b4,stroke-width:2px,color:#2f855a
    classDef yamlGroup fill:#fffff0,stroke:#f6e05e,stroke-width:2px,color:#744210

    class UC_IC_01,UC_IC_03,UC_IC_05,UC_IC_06 icRealized
    class UC_IC_02 icPartial
    class UC_IC_04,UC_IC_07 icBacklog
    class UC_HM_01,UC_HM_03,UC_HM_07,UC_HM_08 hmRealized
    class YAML_IC,YAML_Team yamlNode
    class IC_Start,HM_Start terminalNode

    class EmployeeSide icGroup
    class ManagerSide hmGroup
    class SharedYAML yamlGroup
```

---

## How Both Sides Interlock Post-Hire

* **Day-1 Operating Alignment (`UC-IC-01` ↔ `UC-HM-08`):** The new hire's personal working-style bio aligns directly with the manager's team charter, replacing unspoken assumptions with explicit collaboration norms.
* **Single Source of Telemetry (`UC-IC-02` → `UC-HM-07` & `UC-HM-03`):** As employees continuously log shipped projects and STAR stories into their YAML files, managers aggregate those same skill and scope blocks to spot single-person bus-factor risks (`UC-HM-07`) and detect when a role's real responsibilities have outgrown its formal level (`UC-HM-03`).
* **Stretch Plans, Internal Mobility & Promotion Calibration (`UC-IC-04`/`06`/`07` ↔ `UC-HM-07`/`03`):** Squad bus-factor gaps feed directly into 1:1 IDP stretch assignments (`UC-IC-04`), target squad profiles power internal lateral mobility checks (`UC-IC-07`), and scope-drift audits ensure promotion packets (`UC-IC-06`) reflect actual team level expectations.
