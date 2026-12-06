<!-- file: docs/usecases/employee.md -->
# Actor: Employee / Individual Contributor *(Post-Hire Growth)*

* **Baseline Anchor:** `docs/beyond-job-hunting.md`, `examples/alex-taylor/`, `shared/1_core_resume_template.yaml`, `shared/2_leadership_and_star_template.yaml`, `shared/3_narratives_and_profiles_template.yaml`
* **Role Scope:** An individual currently employed inside an organization using CareerCrucible’s plain-text YAML schemas to log ongoing work telemetry, align working styles with teammates, benchmark internal scope growth, and build evidence-backed performance reviews or promotion packets.

---

## Lifecycle Flow

```mermaid
flowchart TD
    IC(["Employee / Individual Contributor"])

    subgraph SG_Onboarding["1. Team Integration & Telemetry"]
        direction TB
        UC01["UC-IC-01: Generate Personal 'How to Work With Me' Bio"]
        UC02["UC-IC-02: Log Ongoing Project Metrics & STAR Telemetry<br/>(Partial)"]
    end

    subgraph SG_Calibration["2. Internal Scope & Growth Check"]
        direction TB
        UC03["UC-IC-03: Audit Personal Scope Against Next-Level Ladder"]
        UC04["UC-IC-04: Build Individual Development Plan (IDP) Syllabus<br/>(Backlog)"]
    end

    subgraph SG_Advancement["3. Review & Promotion Execution"]
        direction TB
        UC05["UC-IC-05: Compile Performance Review Self-Assessment"]
        UC06["UC-IC-06: Assemble Evidence-Backed Promotion Packet"]
    end

    IC --> UC01 --> UC02 --> UC03
    UC03 -->|"Scope Gaps Found"| UC04 --> UC05
    UC03 -->|"Operating at Next Level"| UC06
    UC05 --> UC06

    style UC02 stroke-dasharray: 5 5
    style UC04 stroke-dasharray: 5 5
```


---

## Use Case Catalog

| ID | Behavior (What the Actor Does) | Explicit Value (What the Actor Gets) | Status | Anchor / Backlog Note |
| :--- | :--- | :--- | :--- | :--- |
| **UC-IC-01** | **Generate Personal "How to Work With Me" Bio:** Synthesizes communication preferences, collaboration norms, and working style from `3_narratives_and_profiles.yaml`. | Accelerates onboarding onto new squads or cross-functional projects by making personal operating norms explicit upfront. | `Realized` | `docs/beyond-job-hunting.md` (*"How to Work With Me"* team charters) |
| **UC-IC-02** | **Log Ongoing Project Metrics & STAR Telemetry:** Incrementally appends shipped projects, incident leadership, and measurable impact into `1_core_resume.yaml` and `2_leadership_and_star.yaml` throughout the year. | Eliminates "recency bias" and year-end scrambling when review cycles arrive while keeping career records continuously up to date. | `Partial` | Schemas support incremental entries (`examples/alex-taylor/`), but lacks a lightweight "quick-log brag entry" prompt. |
| **UC-IC-03** | **Audit Personal Scope Against Next-Level Ladder:** Compares logged YAML accomplishments against internal role-ladder expectations or role-evolution benchmarks. | Gives honest, evidence-grounded clarity on where the employee is already operating at the next level versus where scope gaps remain. | `Realized` | `docs/beyond-job-hunting.md` (Role-evolution audits) |
| **UC-IC-04** | **Build Individual Development Plan (IDP) Syllabus:** Translates next-level ladder gaps (`UC-IC-03`) into a quarterly stretch-assignment and skill-building plan for 1:1s with a manager. | Turns vague growth feedback into concrete, trackable milestones co-owned with leadership. | `Backlog` | Adapt `UC-CN-04` upskilling syllabus into an internal IDP workflow in `docs/beyond-job-hunting.md`. |
| **UC-IC-05** | **Compile Performance Review Self-Assessment:** Filters and formats verified metrics and STAR stories into a concise, impact-focused review narrative. | Produces a clear, defensible self-review grounded in hard proof rather than memory or inflated adjectives. | `Realized` | `docs/beyond-job-hunting.md` (Performance reviews) |
| **UC-IC-06** | **Assemble Evidence-Backed Promotion Packet:** Maps multi-quarter project outcomes and leadership telemetry directly against next-level rubric criteria (`weight >= 4` proof rules). | Delivers a structured promotion case that anticipates calibration-committee scrutiny and blind spots. | `Realized` | `docs/beyond-job-hunting.md` (Promotion packets) |
