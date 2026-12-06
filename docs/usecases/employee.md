# Actor: Employee / Individual Contributor *(Post-Hire Growth)*

* **Baseline Anchor:** `docs/beyond-job-hunting.md`, `examples/alex-taylor/`, `shared/1_core_resume_template.yaml`, `shared/2_leadership_and_star_template.yaml`, `shared/3_narratives_and_profiles_template.yaml`
* **Role Scope:** An individual currently employed inside an organization using CareerCrucible’s plain-text YAML schemas to log ongoing work telemetry, align working styles with teammates, benchmark internal scope growth, evaluate lateral mobility, and build evidence-backed performance reviews or promotion packets.

---

## Lifecycle Flow

> **Visual Legend:**
> * **Node Fill:** Blue (`#e8f1fb`) = Individual Contributor Workflow Step
> * **Status Borders & Icons:** `✅ Realized` = Solid Border | `⚠️ Partial` = Dashed Border (`5 5`) | `🚧 Backlog` = Dotted Border (`2 4`)

```mermaid
flowchart TD
    IC(["Employee / Individual Contributor"])

    subgraph SG_Onboarding["1. Team Integration & Telemetry"]
        direction TB
        UC01["UC-IC-01: Generate Personal 'How to Work With Me' Bio [✅ Realized]"]
        UC02["UC-IC-02: Log Ongoing Project Metrics & STAR Telemetry [⚠️ Partial]"]
    end

    subgraph SG_Calibration["2. Internal Scope, Growth & Mobility Check"]
        direction TB
        UC03["UC-IC-03: Audit Personal Scope Against Next-Level Ladder [✅ Realized]"]
        UC04["UC-IC-04: Build Individual Development Plan (IDP) Syllabus [🚧 Backlog]"]
        UC07["UC-IC-07: Run Internal Mobility / Lateral Squad Fit Audit [🚧 Backlog]"]
    end

    subgraph SG_Advancement["3. Review & Promotion Execution"]
        direction TB
        UC05["UC-IC-05: Compile Performance Review Self-Assessment [✅ Realized]"]
        UC06["UC-IC-06: Assemble Evidence-Backed Promotion Packet [✅ Realized]"]
    end

    IC --> UC01 --> UC02 --> UC03
    UC03 -->|"Scope Gaps Found"| UC04 --> UC05
    UC03 -->|"Operating at Next Level"| UC06
    UC03 -->|"Exploring Lateral Move"| UC07
    UC05 --> UC06

    %% Styling Definitions
    classDef actorNode fill:#ffffff,stroke:#4a5568,stroke-width:2px,color:#1a202c,font-weight:bold
    classDef realizedNode fill:#e8f1fb,stroke:#2b6cb0,stroke-width:2.5px,color:#1a365d
    classDef partialNode fill:#e8f1fb,stroke:#2b6cb0,stroke-width:2px,stroke-dasharray: 5 5,color:#1a365d
    classDef backlogNode fill:#e8f1fb,stroke:#2b6cb0,stroke-width:2px,stroke-dasharray: 2 4,color:#1a365d
    classDef groupBox fill:#f7fafc,stroke:#90cdf4,stroke-width:2px,color:#2b6cb0

    class IC actorNode
    class UC01,UC03,UC05,UC06 realizedNode
    class UC02 partialNode
    class UC04,UC07 backlogNode
    class SG_Onboarding,SG_Calibration,SG_Advancement groupBox
```

---

## Use Case Catalog

| ID | Behavior (What the Actor Does) | Explicit Value (What the Actor Gets) | Status | Anchor / Backlog Note |
| :--- | :--- | :--- | :--- | :--- |
| **UC-IC-01** | **Generate Personal "How to Work With Me" Bio:** Synthesizes communication preferences, collaboration norms, and working style from `3_narratives_and_profiles.yaml`. | Accelerates onboarding onto new squads or cross-functional projects by making personal operating norms explicit upfront. | `✅ Realized` | `docs/beyond-job-hunting.md` (*"How to Work With Me"* team charters) |
| **UC-IC-02** | **Log Ongoing Project Metrics & STAR Telemetry:** Incrementally appends shipped projects, incident leadership, and measurable impact into `1_core_resume.yaml` and `2_leadership_and_star.yaml` throughout the year. | Eliminates "recency bias" and year-end scrambling when review cycles arrive while keeping career records continuously up to date. | `⚠️ Partial` | Schemas support incremental entries (`examples/alex-taylor/`), but lacks a lightweight "quick-log brag entry" prompt. |
| **UC-IC-03** | **Audit Personal Scope Against Next-Level Ladder:** Compares logged YAML accomplishments against internal role-ladder expectations or role-evolution benchmarks. | Gives honest, evidence-grounded clarity on where the employee is already operating at the next level versus where scope gaps remain. | `✅ Realized` | `docs/beyond-job-hunting.md` (Role-evolution audits) |
| **UC-IC-04** | **Build Individual Development Plan (IDP) Syllabus:** Translates next-level ladder gaps (`UC-IC-03`) into a quarterly stretch-assignment and skill-building plan for 1:1s with a manager. | Turns vague growth feedback into concrete, trackable milestones co-owned with leadership. | `🚧 Backlog` | Adapt `UC-CN-04` upskilling syllabus into an internal IDP workflow in `docs/beyond-job-hunting.md`. |
| **UC-IC-05** | **Compile Performance Review Self-Assessment:** Filters and formats verified metrics and STAR stories into a concise, impact-focused review narrative. | Produces a clear, defensible self-review grounded in hard proof rather than memory or inflated adjectives. | `✅ Realized` | `docs/beyond-job-hunting.md` (Performance reviews) |
| **UC-IC-06** | **Assemble Evidence-Backed Promotion Packet:** Maps multi-quarter project outcomes and leadership telemetry directly against next-level rubric criteria (`weight >= 4` proof rules). | Delivers a structured promotion case that anticipates calibration-committee scrutiny and blind spots. | `✅ Realized` | `docs/beyond-job-hunting.md` (Promotion packets) |
| **UC-IC-07** | **Run Internal Mobility / Lateral Squad Fit Audit:** Compares logged YAML skills, STAR telemetry, and personal working-style bio (`UC-IC-01`) against another internal team's `team_operating_profile.yaml`. | Helps employees evaluate lateral transfers or internal rotations using the same Dual-Axis Fit rigor as external roles—retaining talent inside the org. | `🚧 Backlog` | Cross-link `UC-CN-03` Dual-Axis Fit Scoring with `team_operating_profile.yaml` in `docs/beyond-job-hunting.md`. |
