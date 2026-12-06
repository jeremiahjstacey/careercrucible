<!-- file: docs/usecases/interview_panel.md -->
# Actor: Interview Panel *(Calibrated Evaluators)*

* **Baseline Anchor:** `interviewer/hiring_panel_guide.md`
* **Role Scope:** Individual interviewers, technical screeners, and peer evaluators conducting resume normalization, structured interviews, and calibrated `1–5` scoring anchored to a Hiring Manager's `team_operating_profile.yaml` (`UC-HM-01`).

---

## Lifecycle Flow

```mermaid
flowchart TD
    IP(["Interview Panel"])

    subgraph SG_Screening["1. Pre-Interview Calibration"]
        direction TB
        UC01["UC-IP-01: Normalize Resumes via Blind Review"]
        UC02["UC-IP-02: Review Candidate Evidence Gaps & Tier Assignments"]
    end

    subgraph SG_Interview["2. Live Interview Execution"]
        direction TB
        UC03["UC-IP-03: Conduct 4-Tier Structured Interview"]
        UC04["UC-IP-04: Capture & Score Evidence on 1-5 Rubric"]
    end

    subgraph SG_Calibration["3. Panel Alignment"]
        direction TB
        UC05["UC-IP-05: Audit Panelist Scores for Bias & Drift<br/>(Backlog)"]
    end

    IP --> UC01 --> UC02 --> UC03 --> UC04 --> UC05

    style UC05 stroke-dasharray: 5 5
```


---

## Use Case Catalog

| ID | Behavior (What the Actor Does) | Explicit Value (What the Actor Gets) | Status | Anchor / Backlog Note |
| :--- | :--- | :--- | :--- | :--- |
| **UC-IP-01** | **Normalize Resumes via Blind Review:** Strips identifying details, pedigree signals, and formatting polish from incoming resumes to extract verifiable evidence vs. unverified buzzwords. | Reduces halo/affinity bias and ensures every applicant is evaluated on identical evidence standards before ranking (`UC-HM-04`). | `Realized` | `interviewer/hiring_panel_guide.md` (Blind Review Mode) |
| **UC-IP-02** | **Review Candidate Evidence Gaps & Tier Assignments:** Inspects a candidate's normalized evidence profile alongside assigned interview tiers (`UC-HM-05`) prior to the session. | Prevents duplicate questions across panelists and focuses each interviewer on specific unverified claims or scope boundaries. | `Realized` | `interviewer/hiring_panel_guide.md` (4-Tier Interview Guide) |
| **UC-IP-03** | **Conduct 4-Tier Structured Interview:** Executes targeted behavioral and technical probes from the generated interview guide anchored to real team workflows. | Replaces ad-hoc "brainteasers" or gut-feel chats with a consistent, high-signal conversation across all candidates. | `Realized` | `interviewer/hiring_panel_guide.md` (4-Tier Interview Guide) |
| **UC-IP-04** | **Capture & Score Evidence on `1–5` Rubric:** Maps observed candidate responses and concrete examples directly against calibrated `1–5` behavioral and technical anchors. | Produces defensible, evidence-cited ratings rather than vague *"seemed smart"* or *"not a culture fit"* impressions. | `Realized` | `interviewer/hiring_panel_guide.md` (`1–5` scoring rubrics) |
| **UC-IP-05** | **Audit Panelist Scores for Bias & Drift:** Runs raw panelist notes through CareerCrucible's candor protocol to flag unsupported `1` or `5` scores, vibe-based rationales, or unprobed rubric criteria before debrief (`UC-HM-06`). | Catches grader drift and subjective bias before panel calibration, ensuring high-stakes hiring decisions rest on documented proof. | `Backlog` | Add pre-debrief rubric audit prompt to `interviewer/hiring_panel_guide.md`. |


