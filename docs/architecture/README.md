# CareerCrucible System Architecture

> **Core Thesis:** Hiring, career growth, and team calibration work best when both sides of the conversation operate from the same underlying plain-text evidence (`YAML`) and real day-to-day operating norms rather than keyword-stuffed resumes or gut-feel interviews.

---

## Visual Conventions & Status Legend

All architecture diagrams and actor catalog flowcharts share a unified visual grammar so status and ownership are scannable at a glance:

### Actor & Layer Color Coding
* **Slate Gray (`#edf2f7`):** System Foundation, Session Orchestration, and Runtime Guardrails (`UC-AU`)
* **Gold / Amber (`#fefcbf`):** Plain-Text YAML Source of Truth (`1_core_resume.yaml`, `2_leadership_and_star.yaml`, `3_narratives_and_profiles.yaml`, `team_operating_profile.yaml`)
* **Blue (`#e8f1fb`):** Candidate, Student / Entry-Level, and Employee Growth Tracks (`UC-ST`, `UC-CN`, `UC-IC`)
* **Green (`#e6f4ea`):** Hiring Manager & Calibrated Interview Panel Tracks (`UC-HM`, `UC-IP`)
* **Purple Connectors (`#805ad5`):** Two-way conversation bridges and cross-workflow handoffs

### Implementation Status Qualifiers
* **`[✅ Realized]` (Solid Border):** Fully implemented and documented in active prompt workflows (**30 use cases**).
* **`[⚠️ Partial]` (Dashed Border):** Core schema or partial prompt exists, but lacks a dedicated lightweight workflow (**5 use cases**).
* **`[🚧 Backlog]` (Dotted Border):** Identified workflow gap planned for future implementation (**11 use cases**).


---

## High-Level Macro System Map

CareerCrucible is structured as a **closed-loop career flywheel** built on a plain-text YAML spine. Rather than acting as a single-use resume generator, the system carries structured telemetry from early-career translation through two-sided hiring and into post-hire promotion and squad resilience.

```mermaid
flowchart LR
    subgraph Core ["Plain-Text YAML Spine (Application User)"]
        direction LR
        Init["1. Session & Guardrails<br/>(UC-AU-01 to 05)<br/>✅ 3 | ⚠️ 2"]
        YAML[("Plain-Text Schemas<br/>Resume | STAR | Narratives | Team Profile")]
        Persist["Persist State<br/>(UC-AU-06)<br/>✅ 1"]
    end

    subgraph Entry ["Entry Bridge"]
        Student["2. Student / Entry-Level<br/>(UC-ST-01 to 04)<br/>✅ 3 | ⚠️ 1"]
    end

    subgraph Hiring ["Two-Sided Hiring Arena"]
        direction TB
        Cand["3A. Candidate Track<br/>(UC-CN-01 to 11)<br/>✅ 7 | 🚧 4"]
        Emp["3B. Employer Track<br/>(UC-HM-01 to 06, 09-12 & UC-IP-01 to 06)<br/>✅ 10 | ⚠️ 1 | 🚧 5"]
        Cand <-->|"Calibrated Evidence, JDs & Rubrics"| Emp
    end

    subgraph Growth ["Post-Hire Flywheel"]
        direction TB
        IC["4A. Employee Growth<br/>(UC-IC-01 to 07)<br/>✅ 4 | ⚠️ 1 | 🚧 2"]
        Mgr["4B. Team Resilience<br/>(UC-HM-03, 07, 08)<br/>✅ 3"]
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

## Detailed Domain Architecture Index

To keep diagrams readable and easy to maintain, each domain phase is broken out into its own dedicated architecture document mapping all **46 use cases**:


| Architecture Document | Scope & Actors Covered | Use Case Count | Key Architectural Focus |
| :--- | :--- | :---: | :--- |
| **[`careercrucible_macro_architecture.md`](careercrucible_macro_architecture.md)** | **All 6 Actors** (`UC-AU`, `UC-ST`, `UC-CN`, `UC-HM`, `UC-IP`, `UC-IC`) | **46** (`30 ✅`, `5 ⚠️`, `11 🚧`) | End-to-end closed-loop career flywheel connecting plain-text YAML state across entry, two-sided hiring, and post-hire growth. |
| **[`careercrucible_foundation_architecture.md`](careercrucible_foundation_architecture.md)** | **Application User** (`UC-AU-01`–`06`) & **Student / Entry-Level** (`UC-ST-01`–`04`) | **10** (`7 ✅`, `3 ⚠️`, `0 🚧`) | Stateless-to-stateful YAML persistence, human-approved conflict resolution, Zero-PII/air-gapped execution, and non-corporate evidence translation. |
| **[`careercrucible_hiring_architecture.md`](careercrucible_hiring_architecture.md)** | **Candidate** (`UC-CN-01`–`11`), **Hiring Manager** (`UC-HM-01`–`06`, `09`–`12`), & **Interview Panel** (`UC-IP-01`–`06`) | **27** (`17 ✅`, `1 ⚠️`, `9 🚧`) | Two-sided hiring synchronization: calibrated JDs, Dual-Axis Fit & Ranking, evidence appendices, 4-tier gap interviews, perception & bias audits, offer closing, and HR-safe feedback. |
| **[`careercrucible_post_hire_architecture.md`](careercrucible_post_hire_architecture.md)** | **Employee / IC** (`UC-IC-01`–`07`) & **Hiring Manager** (`UC-HM-01`, `03`, `07`, `08`) | **9 unique** (`6 ✅`, `1 ⚠️`, `2 🚧` unique; `11` shown) | Day-1 working-style alignment, continuous STAR telemetry, internal lateral mobility audits, squad bus-factor risk detection, and promotion packet calibration. |

*(Note: `UC-HM-01` and `UC-HM-03` (`2 ✅`) appear in both the Hiring and Post-Hire diagrams because team operating profiles and role-evolution audits govern both external requisitions and internal leveling, summing to **46 unique use cases**: `30 ✅`, `5 ⚠️`, `11 🚧`.)*


---

## Core Architectural Principles

1. **Plain-Text Source of Truth (`YAML`):** All candidate evidence and team operating norms live in local, version-controllable YAML files rather than proprietary databases.
2. **Symmetric Dual-Axis Evaluation:** Both job seekers (`UC-CN-03`) and hiring teams (`UC-HM-04`) evaluate alignment across the same two dimensions: **verified metric/technical proof** and **day-to-day working style**.
3. **Human-in-the-Loop Guardrails (`UC-AU-04`):** Hard constraints—such as resume page limits, bullet word caps, and strict job-title integrity—cannot be silently overridden by AI generation.
4. **Privacy-First & Air-Gapped Ready (`UC-AU-05`):** Sensitive compensation benchmarking and HR calibration workflows support Zero-PII scrubbing and offline local LLM execution (`Ollama`, `LM Studio`, `vLLM`).

---

## Related Use Case Catalogs
* [`docs/usecases/README.md`](../usecases/README.md) — Master use case catalog index and 46-use-case coverage summary
* [`application_user.md`](../usecases/application_user.md) — Session initialization, overlays, and runtime guardrails (`UC-AU-01`–`06`)
* [`student_applicant.md`](../usecases/student_applicant.md) — Early-career and academic evidence translation (`UC-ST-01`–`04`)
* [`candidate.md`](../usecases/candidate.md) — Active job search, career pivots, resume generation, interview prep, and offer negotiation (`UC-CN-01`–`11`)
* [`hiring_manager.md`](../usecases/hiring_manager.md) — Team calibration, JD compilation, candidate ranking, closing briefs, and squad health (`UC-HM-01`–`12`)
* [`interview_panel.md`](../usecases/interview_panel.md) — Blind normalization, evidence appendix ingestion, 4-tier interviews, and `1–5` rubrics (`UC-IP-01`–`06`)
* [`employee.md`](../usecases/employee.md) — Post-hire telemetry, lateral mobility audits, reviews, and promotion packets (`UC-IC-01`–`07`)

