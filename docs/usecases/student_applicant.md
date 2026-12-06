<!-- file: docs/usecases/student_applicant.md -->
# Actor: Student / Entry-Level Applicant

* **Baseline Anchor:** `candidate/candidate_quickstart.md`, `examples/student-entry-level/`, `shared/1_core_resume_template.yaml`, `shared/2_leadership_and_star_template.yaml`
* **Role Scope:** An early-career applicant (college student, bootcamp graduate, or internship seeker) translating academic coursework, capstone projects, club leadership, and part-time work into verifiable evidence without formal full-time career history.
* **Inherited Behaviors:** Once baseline evidence is translated into YAML, this actor also executes standard job-search behaviors from [`candidate.md`](candidate.md) (`UC-CN-02` through `UC-CN-07`).

---

## Lifecycle Flow

```mermaid
flowchart TD
    ST(["Student / Entry-Level Applicant"])

    subgraph SG_Translation["1. Non-Traditional Evidence Translation"]
        direction TB
        UC01["UC-ST-01: Translate Academic & Project Work into YAML"]
        UC02["UC-ST-02: Convert Coursework & Club Roles into STAR Stories"]
    end

    subgraph SG_Targeting["2. Early-Career Calibration"]
        direction TB
        UC03["UC-ST-03: Benchmark Skills Against Entry-Level / Internship Bars"]
        UC04["UC-ST-04: Identify Portfolio & Capstone Gap Projects<br/>(Partial)"]
    end

    subgraph SG_HandOff["3. Standard Application Execution"]
        direction TB
        CN["Execute Candidate Track<br/>(UC-CN-02 to UC-CN-07)"]
    end

    ST --> UC01 --> UC02 --> UC03
    UC03 -->|"Portfolio Gaps Found"| UC04 --> CN
    UC03 -->|"Ready to Apply"| CN

    style UC04 stroke-dasharray: 5 5
```


---

## Use Case Catalog

| ID | Behavior (What the Actor Does) | Explicit Value (What the Actor Gets) | Status | Anchor / Backlog Note |
| :--- | :--- | :--- | :--- | :--- |
| **UC-ST-01** | **Translate Academic & Project Work into YAML:** Maps class labs, hackathons, open-source contributions, and part-time jobs into `1_core_resume.yaml` using the student quick-start rules. | Turns non-corporate experience into structured, metric-backed capability evidence without inflating titles or inventing production scale. | `Realized` | `candidate/candidate_quickstart.md`, `examples/student-entry-level/` |
| **UC-ST-02** | **Convert Coursework & Club Roles into STAR Stories:** Extracts team conflict, debugging breakthroughs, and student-org leadership into `2_leadership_and_star.yaml`. | Gives entry-level applicants concrete behavioral proof points when interviewers ask *"Tell me about a time you handled ambiguity or failure."* | `Realized` | `examples/student-entry-level/` |
| **UC-ST-03** | **Benchmark Skills Against Entry-Level / Internship Bars:** Evaluates student YAML against internship or junior role descriptions using adjusted experience expectations. | Prevents false-negative self-rejection by separating true entry-level requirements from "wish-list" senior buzzwords. | `Realized` | `candidate/candidate_quickstart.md` |
| **UC-ST-04** | **Identify Portfolio & Capstone Gap Projects:** Uses skill-gap outputs (`UC-CN-04`) to scope a concrete weekend/semester build project that proves a missing `core` skill. | Replaces passive tutorial consumption with a tangible, verifiable artifact that satisfies `weight >= 4` evidence rules. | `Partial` | Upskilling syllabus exists (`UC-CN-04`), but lacks a dedicated "project scoping" prompt for students. |

