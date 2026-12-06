# Actor: Candidate *(Active Job Seeker & Career Changer)*

* **Baseline Anchor:** `candidate/candidate_handoff_plan.md`, `shared/1_core_resume_template.yaml`, `shared/2_leadership_and_star_template.yaml`, `shared/3_narratives_and_profiles_template.yaml`
* **Role Scope:** An individual outside a target organization evaluating open roles, auditing skill gaps against market requirements, producing evidence-backed application artifacts, preparing for structured interviews, and negotiating offers.

---

## Lifecycle Flow

> **Visual Legend:**
> * **Node Fill:** Blue (`#e8f1fb`) = Candidate Workflow Step
> * **Status Borders & Icons:** `✅ Realized` = Solid Border | `⚠️ Partial` = Dashed Border (`5 5`) | `🚧 Backlog` = Dotted Border (`2 4`)

```mermaid
flowchart TD
    CN(["Candidate"])

    subgraph SG_Discovery["1. Discovery & Triage"]
        direction TB
        UC01["UC-CN-01: Discover Target Roles [✅ Realized]"]
        UC11["UC-CN-11: Translate Cross-Domain Experience for Pivots [🚧 Backlog]"]
        UC02["UC-CN-02: Generate Pre-Application Company Brief [✅ Realized]"]
        UC03["UC-CN-03: Run Dual-Axis Fit Scoring [✅ Realized]"]
    end

    subgraph SG_Calibration["2. Gap Analysis & Readiness"]
        direction TB
        UC04["UC-CN-04: Generate Skill-Gap Upskilling Syllabus [✅ Realized]"]
        UC05["UC-CN-05: Map STAR Stories to Competencies [✅ Realized]"]
    end

    subgraph SG_Execution["3. Application, Interview & Offer Execution"]
        direction TB
        UC06["UC-CN-06: Generate Evidence-Backed .docx Resume [✅ Realized]"]
        UC09["UC-CN-09: Generate Evidence-Backed Outreach & Referral Notes [🚧 Backlog]"]
        UC07["UC-CN-07: Run Gap-Targeted Interview Prep [✅ Realized]"]
        UC08["UC-CN-08: Capture Post-Interview Debrief & Feedback [🚧 Backlog]"]
        UC10["UC-CN-10: Benchmark Offer & Prepare Negotiation Brief [🚧 Backlog]"]
    end

    CN --> UC01
    UC01 -->|"Standard Track"| UC02
    UC01 -->|"Career Pivot"| UC11 --> UC02
    UC02 --> UC03
    UC03 -->|"Gaps Identified"| UC04 --> UC05
    UC03 -->|"Strong Fit"| UC05
    UC05 --> UC06 --> UC09 --> UC07 --> UC08 --> UC10

    %% Styling Definitions
    classDef actorNode fill:#ffffff,stroke:#4a5568,stroke-width:2px,color:#1a202c,font-weight:bold
    classDef realizedNode fill:#e8f1fb,stroke:#2b6cb0,stroke-width:2.5px,color:#1a365d
    classDef backlogNode fill:#e8f1fb,stroke:#2b6cb0,stroke-width:2px,stroke-dasharray: 2 4,color:#1a365d
    classDef groupBox fill:#f7fafc,stroke:#90cdf4,stroke-width:2px,color:#2b6cb0

    class CN actorNode
    class UC01,UC02,UC03,UC04,UC05,UC06,UC07 realizedNode
    class UC08,UC09,UC10,UC11 backlogNode
    class SG_Discovery,SG_Calibration,SG_Execution groupBox
```

---

## Use Case Catalog

| ID | Behavior (What the Actor Does) | Explicit Value (What the Actor Gets) | Status | Anchor / Backlog Note |
| :--- | :--- | :--- | :--- | :--- |
| **UC-CN-01** | **Discover Target Roles:** Provides core YAML skills/narratives to identify aligned job titles, adjacent career pivots, and search criteria. | Expands job search beyond obvious title matches using verified strengths and career goals. | `✅ Realized` | `candidate/candidate_handoff_plan.md` (Job discovery prompt) |
| **UC-CN-02** | **Generate Pre-Application Company Brief:** Supplies a target company name and job description to analyze business context, team norms, and potential red flags. | Avoids wasting application effort on misaligned cultures and prepares informed questions before applying. | `✅ Realized` | `candidate/candidate_handoff_plan.md` (Company brief workflow) |
| **UC-CN-03** | **Run Dual-Axis Fit Scoring:** Evaluates verified YAML evidence against a target JD across both **technical/domain capability** and **working-style/culture alignment**. | Produces an objective Go/No-Go decision score with candid blind-spot callouts instead of AI flattery. | `✅ Realized` | `CAREERCRUCIBLE_PLAN.md` (`Acknowledge → Ground → Calibrate`) |
| **UC-CN-04** | **Generate Skill-Gap Upskilling Syllabus:** Reviews missing `core` vs. `complementary` competencies surfaced during fit scoring to build a targeted learning plan. | Turns rejection risks or skill deficits into a prioritized, actionable study roadmap. | `✅ Realized` | `candidate/candidate_handoff_plan.md` (Upskilling syllabus) |
| **UC-CN-05** | **Map STAR Stories to Competencies:** Links behavioral telemetry (`2_leadership_and_star.yaml`) and metric bullets (`1_core_resume.yaml`) to target role requirements. | Ensures every high-weight claim (`weight >= 4`) is backed by verifiable proof rather than unsubstantiated buzzwords. | `✅ Realized` | `shared/2_leadership_and_star_template.yaml` (Hierarchical graph) |
| **UC-CN-06** | **Generate Evidence-Backed `.docx` Resume:** Compiles filtered, role-relevant facts and metrics into a formatted Word document constrained by page/word limits. | Delivers a tailored, submission-ready resume without fabricating skills or manually reformatting Word files. | `✅ Realized` | `candidate/candidate_handoff_plan.md` (`.docx` rendering) |
| **UC-CN-07** | **Run Gap-Targeted Interview Prep:** Rehearses behavioral and technical questions specifically generated from weak spots or ambiguities in their fit score. | Prepares the candidate for the toughest questions a calibrated hiring panel is likely to probe. | `✅ Realized` | `candidate/candidate_handoff_plan.md` (Interview prep workflow) |
| **UC-CN-08** | **Capture Post-Interview Debrief & Feedback:** Logs actual interview questions asked, panel reactions, and rejection/offer feedback back into YAML telemetry. | Creates a continuous feedback loop that sharpens STAR stories and calibrates future fit scoring. | `🚧 Backlog` | Add post-interview retrospective prompt to `candidate_handoff_plan.md`. |
| **UC-CN-09** | **Generate Evidence-Backed Outreach & Referral Notes:** Synthesizes top `weight >= 4` proof points and Dual-Axis Fit Score findings (`UC-CN-03`) into concise recruiter messages or warm employee referral requests. | Replaces generic *"I'd love to connect"* outreach with high-signal, verified evidence that gets past the cold-application black hole. | `🚧 Backlog` | Add outreach & referral prompt to `candidate/candidate_handoff_plan.md`. |
| **UC-CN-10** | **Benchmark Offer & Prepare Negotiation Brief:** Evaluates a formal offer (base, equity, scope, title level) against `docs/market-benchmarking.md` data and verified YAML evidence to draft counter-offer talking points. | Grounds compensation and leveling negotiations in objective market benchmarks and proven impact rather than guesswork or anxiety. | `🚧 Backlog` | Leverage `docs/market-benchmarking.md` to build an offer-evaluation prompt in `candidate/candidate_handoff_plan.md`. |
| **UC-CN-11** | **Translate Cross-Domain Experience for Career Pivots:** Maps transferable systems, leadership, and problem-solving telemetry from a prior industry into target-domain vocabulary without altering job titles or fabricating metrics. | Enables mid-career switchers to pass domain-specific screening while strictly preserving CareerCrucible's title-integrity guardrails. | `🚧 Backlog` | Extend `UC-CN-01` discovery rules in `candidate/candidate_handoff_plan.md` with pivot-translation rules. |
