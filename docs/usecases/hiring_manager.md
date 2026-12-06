# Actor: Hiring Manager *(Role Owner & Team Lead)*

* **Baseline Anchor:** `interviewer/hiring_panel_guide.md`, `team_operating_profile.yaml`, `docs/beyond-job-hunting.md`, `docs/market-benchmarking.md`
* **Role Scope:** A team lead or hiring manager defining how their squad actually operates, calibrating role requirements against real team needs, ranking applicants on verified evidence, closing finalists, and managing ongoing team capability and resilience.

---

## Lifecycle Flow

> **Visual Legend:**
> * **Node Fill:** Green (`#e6f4ea`) = Employer / Team Lead Workflow Step
> * **Status Borders & Icons:** `✅ Realized` = Solid Border | `⚠️ Partial` = Dashed Border (`5 5`) | `🚧 Backlog` = Dotted Border (`2 4`)

```mermaid
flowchart TD
    HM(["Hiring Manager"])

    subgraph Definition["1. Team Reality & Role Calibration"]
        direction TB
        UC01["UC-HM-01: Capture Team Operating Profile [✅ Realized]"]
        UC02["UC-HM-02: Benchmark Role Against Market Postings [✅ Realized]"]
        UC03["UC-HM-03: Audit Role Evolution & Scope Drift [✅ Realized]"]
        UC12["UC-HM-12: Audit External Employer Perception vs. Team Reality [✅ Realized]"]
        UC09["UC-HM-09: Compile Calibrated JD & Screen Questions [⚠️ Partial]"]
    end

    subgraph Selection["2. Candidate Evaluation, Closing & Feedback"]
        direction TB
        UC04["UC-HM-04: Rank Normalized Candidate Profiles [✅ Realized]"]
        UC05["UC-HM-05: Generate 4-Tier Interview Guide & Rubric [✅ Realized]"]
        UC06["UC-HM-06: Synthesize Post-Interview Debrief & Hire Signal [🚧 Backlog]"]
        UC10["UC-HM-10: Generate Candidate Closing & Role-Fit Brief [🚧 Backlog]"]
        UC11["UC-HM-11: Draft HR-Safe Candidate Feedback Digest [🚧 Backlog]"]
    end

    subgraph OrgHealth["3. Ongoing Team Resilience"]
        direction TB
        UC07["UC-HM-07: Run Squad Bus-Factor Audit [✅ Realized]"]
        UC08["UC-HM-08: Publish 'How to Work With Me' Team Charter [✅ Realized]"]
    end

    HM --> UC01
    UC01 --> UC02 --> UC09
    UC01 --> UC03 --> UC09
    UC01 --> UC12 --> UC09
    UC09 --> UC04 --> UC05 --> UC06
    UC06 -->|"Selected Finalist"| UC10
    UC06 -->|"Not Selected"| UC11
    UC01 --> UC07
    UC01 --> UC08

    %% Styling Definitions
    classDef actorNode fill:#ffffff,stroke:#4a5568,stroke-width:2px,color:#1a202c,font-weight:bold
    classDef realizedNode fill:#e6f4ea,stroke:#2f855a,stroke-width:2.5px,color:#1c4532
    classDef partialNode fill:#e6f4ea,stroke:#2f855a,stroke-width:2px,stroke-dasharray: 5 5,color:#1c4532
    classDef backlogNode fill:#e6f4ea,stroke:#2f855a,stroke-width:2px,stroke-dasharray: 2 4,color:#1c4532
    classDef groupBox fill:#f7fafc,stroke:#9ae6b4,stroke-width:2px,color:#2f855a

    class HM actorNode
    class UC01,UC02,UC03,UC04,UC05,UC07,UC08,UC12 realizedNode
    class UC09 partialNode
    class UC06,UC10,UC11 backlogNode
    class Definition,Selection,OrgHealth groupBox

```

---

## Use Case Catalog

| ID | Behavior (What the Actor Does) | Explicit Value (What the Actor Gets) | Status | Anchor / Backlog Note |
| :--- | :--- | :--- | :--- | :--- |
| **UC-HM-01** | **Capture Team Operating Profile:** Documents real daily workflows, communication norms, technical constraints, and collaboration expectations in `team_operating_profile.yaml`. | Anchors hiring and team management to how work actually gets done rather than generic HR job descriptions. | `✅ Realized` | `interviewer/hiring_panel_guide.md` (`team_operating_profile.yaml`) |
| **UC-HM-02** | **Benchmark Role Against Market Postings:** Pastes 5–15 external job postings into Zero-PII mode to compare internal team expectations against broader market demand. | Calibrates whether a requisition's required skills are realistic for the market before opening a search. | `✅ Realized` | `docs/market-benchmarking.md` |
| **UC-HM-03** | **Audit Role Evolution & Scope Drift:** Compares existing team members' actual work against formal role ladders to detect when a role's scope has shifted. | Ensures new requisitions (and internal promotions) reflect the true level and responsibilities required today. | `✅ Realized` | `docs/beyond-job-hunting.md` (Role-evolution audits) |
| **UC-HM-04** | **Rank Normalized Candidate Profiles:** Evaluates blind-reviewed candidate evidence profiles (`UC-IP-01`) across technical proof and team operating fit in a Dual-Axis Ranking Matrix. | Separates candidates with proven, metric-backed outcomes from keyword-stuffed resumes without demographic or formatting bias. | `✅ Realized` | `interviewer/hiring_panel_guide.md` (Dual-Axis Ranking Matrix) |
| **UC-HM-05** | **Generate 4-Tier Interview Guide & Rubric:** Produces structured interview questions and `1–5` scoring anchors tailored to probe gaps in top-ranked candidates' evidence. | Equips the hiring panel with a fair, repeatable evaluation instrument tied directly to `team_operating_profile.yaml`. | `✅ Realized` | `interviewer/hiring_panel_guide.md` (4-Tier Interview Guide) |
| **UC-HM-06** | **Synthesize Post-Interview Debrief & Hire Signal:** Aggregates completed `1–5` panel scorecards against `team_operating_profile.yaml` to surface consensus, disagreements, and unverified risks. | Replaces gut-feel debriefs with an auditable, evidence-grounded hire/no-hire decision. | `🚧 Backlog` | Add debrief synthesis prompt to `interviewer/hiring_panel_guide.md`. |
| **UC-HM-07** | **Run Squad Bus-Factor Audit:** Aggregates team members' YAML skill blocks to identify single points of failure and critical capability concentration. | Surfaces operational risk early and prioritizes cross-training or targeted hiring to close single-person dependencies. | `✅ Realized` | `docs/beyond-job-hunting.md` (Squad bus-factor audits) |
| **UC-HM-08** | **Publish "How to Work With Me" Team Charter:** Synthesizes leadership preferences and team operating norms into a clear working-style charter. | Accelerates new-hire onboarding and reduces cross-functional friction by making unspoken expectations explicit. | `✅ Realized` | `docs/beyond-job-hunting.md` (*"How to Work With Me"* team charters) |
| **UC-HM-09** | **Compile Calibrated Job Description & Screen Questions:** Generates a bias-checked job posting and 3–5 recruiter phone-screen questions directly from `team_operating_profile.yaml` (`UC-HM-01`) and market benchmarks (`UC-HM-02`). | Prevents requisitions from reverting to bloated "wish-list" JDs and ensures initial recruiter screens filter on real team constraints. | `⚠️ Partial` | Calibrated JD prompt exists in `docs/beyond-job-hunting.md` (Section 4); link `team_operating_profile.yaml` and add 3–5 recruiter phone-screen questions in `interviewer/hiring_panel_guide.md`. |
| **UC-HM-10** | **Generate Candidate Closing & Role-Fit Brief:** Maps `team_operating_profile.yaml` strengths, growth opportunities, and squad charter (`UC-HM-08`) against a finalist's stated career goals to support verbal offer closing. | Equips the hiring manager with authentic, team-specific reasons why the role fits the finalist's trajectory—improving offer acceptance rates. | `🚧 Backlog` | Add post-selection closing prompt to `interviewer/hiring_panel_guide.md`. |
| **UC-HM-11** | **Draft HR-Safe Candidate Feedback Digest:** Translates completed `1–5` interview rubric gaps (`UC-HM-06`) into concise, constructive, compliance-safe rejection feedback when a candidate requests or qualifies for a debrief. | Closes the two-sided hiring conversation with transparency and respect while avoiding subjective or legally risky commentary. | `🚧 Backlog` | Add compliance-guarded candidate feedback template to `interviewer/hiring_panel_guide.md`. |
| **UC-HM-12** | **Audit External Employer Perception vs. Team Reality:** Triangulates public employee reviews, engineering reputation, and JD framing against `team_operating_profile.yaml` (`Acknowledge → Ground → Calibrate`) to surface real team deltas and reverse-interview Q&A. | Equips hiring managers and panelists with candid, non-defensive answers to sharp candidate due-diligence questions while catching JD expectation mismatches early. | `✅ Realized` | `interviewer/hiring_panel_guide.md` (Step 4 & Guardrail #6), `CAREERCRUCIBLE_PLAN.md` (Guardrail #10) |
