# Actor: Interview Panel *(Calibrated Evaluators)*

* **Baseline Anchor:** `interviewer/hiring_panel_guide.md`
* **Role Scope:** Individual interviewers, technical screeners, and peer evaluators conducting resume normalization, structured evidence ingestion, structured interviews, and calibrated `1–5` scoring anchored to a Hiring Manager's `team_operating_profile.yaml` (`UC-HM-01`).

---

## Lifecycle Flow

> **Visual Legend:**
> * **Node Fill:** Green (`#e6f4ea`) = Employer / Evaluator Workflow Step
> * **Status Borders & Icons:** `✅ Realized` = Solid Border | `⚠️ Partial` = Dashed Border (`5 5`) | `🚧 Backlog` = Dotted Border (`2 4`)

```mermaid
flowchart TD
    IP(["Interview Panel"])

    subgraph SG_Screening["1. Pre-Interview Calibration & Evidence Ingestion"]
        direction TB
        UC01["UC-IP-01: Normalize Resumes via Blind Review [✅ Realized]"]
        UC06["UC-IP-06: Ingest Candidate Structured Evidence Appendix [🚧 Backlog]"]
        UC02["UC-IP-02: Review Candidate Evidence Gaps & Tier Assignments [✅ Realized]"]
    end

    subgraph SG_Interview["2. Live Interview Execution"]
        direction TB
        UC03["UC-IP-03: Conduct 4-Tier Structured Interview [✅ Realized]"]
        UC04["UC-IP-04: Capture & Score Evidence on 1-5 Rubric [✅ Realized]"]
    end

    subgraph SG_Calibration["3. Panel Alignment"]
        direction TB
        UC05["UC-IP-05: Audit Panelist Scores for Bias & Drift [🚧 Backlog]"]
    end

    IP --> UC01 --> UC02
    IP -. "Optional Opt-In" .-> UC06 --> UC02
    UC02 --> UC03 --> UC04 --> UC05

    %% Styling Definitions
    classDef actorNode fill:#ffffff,stroke:#4a5568,stroke-width:2px,color:#1a202c,font-weight:bold
    classDef realizedNode fill:#e6f4ea,stroke:#2f855a,stroke-width:2.5px,color:#1c4532
    classDef backlogNode fill:#e6f4ea,stroke:#2f855a,stroke-width:2px,stroke-dasharray: 2 4,color:#1c4532
    classDef groupBox fill:#f7fafc,stroke:#9ae6b4,stroke-width:2px,color:#2f855a

    class IP actorNode
    class UC01,UC02,UC03,UC04 realizedNode
    class UC05,UC06 backlogNode
    class SG_Screening,SG_Interview,SG_Calibration groupBox
```

---

## Use Case Catalog

| ID | Behavior (What the Actor Does) | Explicit Value (What the Actor Gets) | Status | Anchor / Backlog Note |
| :--- | :--- | :--- | :--- | :--- |
| **UC-IP-01** | **Normalize Resumes via Blind Review:** Strips identifying details, pedigree signals, and formatting polish from incoming resumes to extract verifiable evidence vs. unverified buzzwords. | Reduces halo/affinity bias and ensures every applicant is evaluated on identical evidence standards before ranking (`UC-HM-04`). | `✅ Realized` | `interviewer/hiring_panel_guide.md` (Blind Review Mode) |
| **UC-IP-02** | **Review Candidate Evidence Gaps & Tier Assignments:** Inspects a candidate's normalized evidence profile alongside assigned interview tiers (`UC-HM-05`) prior to the session. | Prevents duplicate questions across panelists and focuses each interviewer on specific unverified claims or scope boundaries. | `✅ Realized` | `interviewer/hiring_panel_guide.md` (4-Tier Interview Guide) |
| **UC-IP-03** | **Conduct 4-Tier Structured Interview:** Executes targeted behavioral and technical probes from the generated interview guide anchored to real team workflows. | Replaces ad-hoc "brainteasers" or gut-feel chats with a consistent, high-signal conversation across all candidates. | `✅ Realized` | `interviewer/hiring_panel_guide.md` (4-Tier Interview Guide) |
| **UC-IP-04** | **Capture & Score Evidence on `1–5` Rubric:** Maps observed candidate responses and concrete examples directly against calibrated `1–5` behavioral and technical anchors. | Produces defensible, evidence-cited ratings rather than vague *"seemed smart"* or *"not a culture fit"* impressions. | `✅ Realized` | `interviewer/hiring_panel_guide.md` (`1–5` scoring rubrics) |
| **UC-IP-05** | **Audit Panelist Scores for Bias & Drift:** Runs raw panelist notes through CareerCrucible's candor protocol to flag unsupported `1` or `5` scores, vibe-based rationales, or unprobed rubric criteria before debrief (`UC-HM-06`). | Catches grader drift and subjective bias before panel calibration, ensuring high-stakes hiring decisions rest on documented proof. | `🚧 Backlog` | Add pre-debrief rubric audit prompt to `interviewer/hiring_panel_guide.md`. |
| **UC-IP-06** | **Ingest Candidate Structured Evidence Appendix:** Parses an opt-in, PII-stripped YAML evidence summary submitted alongside a resume to link claims directly to verifiable STAR outcomes before interviews. | Eliminates lossy resume-to-rubric translation (`UC-IP-01`) and lets calibrated panels spend live interview time probing deeper edge cases. | `🚧 Backlog` | Define optional two-sided evidence-appendix schema in `shared/` and `interviewer/hiring_panel_guide.md`. |
