<!-- file: docs/usecases/hiring_manager.md -->
# Actor: Hiring Manager *(Role Owner & Team Lead)*

* **Baseline Anchor:** `interviewer/hiring_panel_guide.md`, `team_operating_profile.yaml`, `docs/beyond-job-hunting.md`, `docs/market-benchmarking.md`
* **Role Scope:** A team lead or hiring manager defining how their squad actually operates, calibrating role requirements against real team needs, ranking applicants on verified evidence, and managing ongoing team capability and resilience.

---

## Lifecycle Flow

```mermaid
flowchart TD
    HM(["Hiring Manager"])

    subgraph Definition["1. Team Reality & Role Calibration"]
        direction TB
        UC01["UC-HM-01: Capture Team Operating Profile"]
        UC02["UC-HM-02: Benchmark Role Against Market Postings"]
        UC03["UC-HM-03: Audit Role Evolution & Scope Drift"]
    end

    subgraph Selection["2. Candidate Evaluation & Hiring"]
        direction TB
        UC04["UC-HM-04: Rank Normalized Candidate Profiles"]
        UC05["UC-HM-05: Generate 4-Tier Interview Guide & Rubric"]
        UC06["UC-HM-06: Synthesize Post-Interview Debrief & Hire Signal\n[Backlog]"]
    end

    subgraph OrgHealth["3. Ongoing Team Resilience"]
        direction TB
        UC07["UC-HM-07: Run Squad Bus-Factor Audit"]
        UC08["UC-HM-08: Publish 'How to Work With Me' Team Charter"]
    end

    HM --> UC01
    UC01 --> UC02 --> UC04
    UC01 --> UC03 --> UC04
    UC04 --> UC05 --> UC06
    UC01 --> UC07
    UC01 --> UC08

    style UC06 stroke-dasharray: 5 5
```

---

## Use Case Catalog

| ID | Behavior (What the Actor Does) | Explicit Value (What the Actor Gets) | Status | Anchor / Backlog Note |
| :--- | :--- | :--- | :--- | :--- |
| **UC-HM-01** | **Capture Team Operating Profile:** Documents real daily workflows, communication norms, technical constraints, and collaboration expectations in `team_operating_profile.yaml`. | Anchors hiring and team management to how work actually gets done rather than generic HR job descriptions. | `Realized` | `interviewer/hiring_panel_guide.md` (`team_operating_profile.yaml`) |
| **UC-HM-02** | **Benchmark Role Against Market Postings:** Pastes 5–15 external job postings into Zero-PII mode to compare internal team expectations against broader market demand. | Calibrates whether a requisition's required skills are realistic for the market before opening a search. | `Realized` | `docs/market-benchmarking.md` |
| **UC-HM-03** | **Audit Role Evolution & Scope Drift:** Compares existing team members' actual work against formal role ladders to detect when a role's scope has shifted. | Ensures new requisitions (and internal promotions) reflect the true level and responsibilities required today. | `Realized` | `docs/beyond-job-hunting.md` (Role-evolution audits) |
| **UC-HM-04** | **Rank Normalized Candidate Profiles:** Evaluates blind-reviewed candidate evidence profiles (`UC-IP-01`) across technical proof and team operating fit in a Dual-Axis Ranking Matrix. | Separates candidates with proven, metric-backed outcomes from keyword-stuffed resumes without demographic or formatting bias. | `Realized` | `interviewer/hiring_panel_guide.md` (Dual-Axis Ranking Matrix) |
| **UC-HM-05** | **Generate 4-Tier Interview Guide & Rubric:** Produces structured interview questions and `1–5` scoring anchors tailored to probe gaps in top-ranked candidates' evidence. | Equips the hiring panel with a fair, repeatable evaluation instrument tied directly to `team_operating_profile.yaml`. | `Realized` | `interviewer/hiring_panel_guide.md` (4-Tier Interview Guide) |
| **UC-HM-06** | **Synthesize Post-Interview Debrief & Hire Signal:** Aggregates completed `1–5` panel scorecards against `team_operating_profile.yaml` to surface consensus, disagreements, and unverified risks. | Replaces gut-feel debriefs with an auditable, evidence-grounded hire/no-hire decision. | `Backlog` | Add debrief synthesis prompt to `interviewer/hiring_panel_guide.md`. |
| **UC-HM-07** | **Run Squad Bus-Factor Audit:** Aggregates team members' YAML skill blocks to identify single points of failure and critical capability concentration. | Surfaces operational risk early and prioritizes cross-training or targeted hiring to close single-person dependencies. | `Realized` | `docs/beyond-job-hunting.md` (Squad bus-factor audits) |
| **UC-HM-08** | **Publish "How to Work With Me" Team Charter:** Synthesizes leadership preferences and team operating norms into a clear working-style charter. | Accelerates new-hire onboarding and reduces cross-functional friction by making unspoken expectations explicit. | `Realized` | `docs/beyond-job-hunting.md` (*"How to Work With Me"* team charters) |

