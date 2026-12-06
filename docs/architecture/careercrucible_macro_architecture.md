# CareerCrucible High-Level Macro Architecture (Full 46-Use-Case Scope)

## Overview

This lightweight macro map provides an executive navigation view of **CareerCrucible’s end-to-end architecture** across all **46 use cases** (`30 Realized`, `5 Partial`, `11 Backlog`). Rather than rendering every individual node in a single crowded graph, it shows how the **Plain-Text YAML Spine** connects the **Entry Bridge**, **Two-Sided Hiring Arena**, and **Post-Hire Growth Flywheel**, linking out to the detailed domain diagrams.


---

## High-Level System Map

```mermaid
flowchart LR
    subgraph Core ["Plain-Text YAML Spine (Application User)"]
        direction LR
        Init["1. Session & Guardrails<br/>UC-AU-01, 02 (⚠️)<br/>UC-AU-03 to 05 (✅)"]
        YAML[("Plain-Text Schemas<br/>Resume | STAR | Narratives | Team Profile")]
        Persist["Persist State<br/>UC-AU-06 (✅)"]
    end

    subgraph Entry ["Entry Bridge"]
        Student["2. Student / Entry-Level<br/>UC-ST-01 to 03 (✅)<br/>UC-ST-04 (⚠️)"]
    end

    subgraph Hiring ["Two-Sided Hiring Arena"]
        direction TB
        Cand["3A. Candidate Track<br/>UC-CN-01 to 07 (✅)<br/>UC-CN-08 to 11 (🚧)"]
        Emp["3B. Employer Track (HM & Panel)<br/>UC-HM-01 to 05, 12 & UC-IP-01 to 04 (✅)<br/>UC-HM-09 (⚠️) | UC-HM-06, 10–11 & UC-IP-05, 06 (🚧)"]
        Cand <-->|"Calibrated Evidence, Rubrics & Feedback"| Emp
    end

    subgraph Growth ["Post-Hire Flywheel"]
        direction TB
        IC["4A. Employee Growth<br/>UC-IC-01, 03, 05, 06 (✅)<br/>UC-IC-02 (⚠️) | UC-IC-04, 07 (🚧)"]
        Mgr["4B. Team Resilience<br/>UC-HM-03, 07, 08 (✅)"]
        IC <-->|"Scope, Mobility & Norms"| Mgr
    end

    %% Macro Flow
    Init <--> YAML
    Init --> Student & Hiring
    Student --> Cand
    Hiring ==>|"Hired"| Growth
    Hiring & Growth -. "Updated Telemetry" .-> Persist --> YAML

    %% Styling
    classDef foundation fill:#edf2f7,stroke:#4a5568,stroke-width:2px,color:#1a202c
    classDef yaml fill:#fefcbf,stroke:#d69e2e,stroke-width:2.5px,color:#744210,font-weight:bold
    classDef cand fill:#e8f1fb,stroke:#2b6cb0,stroke-width:2px,color:#1a365d
    classDef emp fill:#e6f4ea,stroke:#2f855a,stroke-width:2px,color:#1c4532

    class Init,Persist foundation
    class YAML yaml
    class Student,Cand,IC cand
    class Emp,Mgr emp
```

---

## Detailed Domain Diagrams

1. **[System Foundation & Student Entry (`careercrucible_foundation_architecture.md`)](careercrucible_foundation_architecture.md)** — Session initialization (`UC-AU-01`–`06`), human-in-the-loop rule conflict resolution, Zero-PII/air-gapped execution, and non-traditional student evidence translation (`UC-ST-01`–`04`).
2. **[Two-Sided Hiring Architecture (`careercrucible_hiring_architecture.md`)](careercrucible_hiring_architecture.md)** — Parallel mapping of Candidate (`UC-CN-01`–`11`), Hiring Manager (`UC-HM-01`–`12`), and Interview Panel (`UC-IP-01`–`06`) workflows across screening, interviews, feedback digests, and offer negotiation.
3. **[Post-Hire Growth & Internal Promotion Loop (`careercrucible_post_hire_architecture.md`)](careercrucible_post_hire_architecture.md)** — Continuous telemetry capture (`UC-IC-01`–`07`) interlocked with squad bus-factor audits, lateral mobility, role-evolution drift checks, and promotion packets (`UC-HM-03`/`07`/`08`).

