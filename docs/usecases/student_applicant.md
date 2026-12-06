# Actor: Student / Entry-Level Applicant

* **Baseline Anchor:** `candidate/candidate_quickstart.md`, `examples/student-entry-level/`, `shared/1_core_resume_template.yaml`, `shared/2_leadership_and_star_template.yaml`
* **Role Scope:** An early-career applicant (college student, bootcamp graduate, or internship seeker) translating academic coursework, capstone projects, club leadership, and part-time work into verifiable evidence without formal full-time career history.
* **Inherited Behaviors:** Once baseline evidence is translated into YAML, this actor also executes standard job-search behaviors from [`candidate.md`](candidate.md) (`UC-CN-02` through `UC-CN-10`).

---

## Lifecycle Flow

```mermaid
flowchart TD
    ST(["Student / Entry-Level Applicant"])

    subgraph SG_Translation["1. Non-Traditional Evidence Translation"]
        direction TB
        UC01["[✅ Realized] UC-ST-01: Translate Academic & Project Work into YAML"]
        UC02["[✅ Realized] UC-ST-02: Convert Coursework & Club Roles into STAR Stories"]
    end

    subgraph SG_Targeting["2. Early-Career Calibration"]
        direction TB
        UC03["[✅ Realized] UC-ST-03: Benchmark Skills Against Entry-Level / Internship Bars"]
        UC04["[⚠️ Partial] UC-ST-04: Identify Portfolio & Capstone Gap Projects"]
    end

    subgraph SG_HandOff["3. Standard Application Execution"]
        direction TB
        CN["Execute Candidate Track<br/>(UC-CN-02 to UC-CN-10)"]
    end

    ST --> UC01 --> UC02 --> UC03
    UC03 -->|"Portfolio Gaps Found"| UC04 --> CN
    UC03 -->|"Ready to Apply"| CN

    %% Styling Definitions
    classDef terminalNode fill:#ffffff,stroke:#2b6cb0,stroke-width:2px,color:#1a365d,font-weight:bold
    classDef stNode fill:#e8f1fb,stroke:#2b6cb0,stroke-width:2px,color:#1a365d
    classDef handoffNode fill:#fefcbf,stroke:#d69e2e,stroke-width:2px,color:#744210
    classDef stGroup fill:#f7fafc,stroke:#90cdf4,stroke-width:2px,color:#2b6cb0

    class ST terminalNode
    class UC01,UC02,UC03,UC04 stNode
    class CN handoffNode
    class SG_Translation,SG_Targeting,SG_HandOff stGroup

    %% Status Border Qualifiers
    style UC01 stroke-width:2.5px
    style UC02 stroke-width:2.5px
    style UC03 stroke-width:2.5px
    style UC04 stroke-dasharray: 5 5
```

---

## Use Case Catalog

| ID | Behavior (What the Actor Does) | Explicit Value (What the Actor Gets) | Status | Anchor / Backlog Note |
| :--- | :--- | :--- | :--- | :--- |
| **UC-ST-01** | **Translate Academic & Project Work into YAML:** Maps class labs, hackathons, open-source contributions, and part-time jobs into `1_core_resume.yaml` using the student quick-start rules. | Turns non-corporate experience into structured, metric-backed capability evidence without inflating titles or inventing production scale. | `✅ Realized` | `candidate/candidate_quickstart.md`, `examples/student-entry-level/` |
| **UC-ST-02** | **Convert Coursework & Club Roles into STAR Stories:** Extracts team conflict, debugging breakthroughs, and student-org leadership into `2_leadership_and_star.yaml`. | Gives entry-level applicants concrete behavioral proof points when interviewers ask *"Tell me about a time you handled ambiguity or failure."* | `✅ Realized` | `examples/student-entry-level/` |
| **UC-ST-03** | **Benchmark Skills Against Entry-Level / Internship Bars:** Evaluates student YAML against internship or junior role descriptions using adjusted experience expectations. | Prevents false-negative self-rejection by separating true entry-level requirements from "wish-list" senior buzzwords. | `✅ Realized` | `candidate/candidate_quickstart.md` |
| **UC-ST-04** | **Identify Portfolio & Capstone Gap Projects:** Uses skill-gap outputs (`UC-CN-04`) to scope a concrete weekend/semester build project that proves a missing `core` skill. | Replaces passive tutorial consumption with a tangible, verifiable artifact that satisfies `weight >= 4` evidence rules. | `⚠️ Partial` | Upskilling syllabus exists (`UC-CN-04`), but lacks a dedicated "project scoping" prompt for students. |
