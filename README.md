# CareerCrucible

**A career catalyst and hiring calibration toolkit that turns real work history into tailored job applications, fair interview scorecards, and team growth plans—powered by zero-install, plain-text templates that work with any AI.**

---

## What Is CareerCrucible?

Most people keep their career history trapped in static Word documents that have to be painfully rewritten for every job application—and most hiring teams end up screening resumes based on buzzwords rather than real proof.

**CareerCrucible solves both sides of that problem without requiring you to install any software:**

* **If you're advancing your career or job hunting:** Organize your real accomplishments, metrics, and work style once into simple plain-text templates. From there, any AI assistant (ChatGPT, Claude, Gemini, or local models) can score how well you fit a job, spot skill gaps, research company culture, build tailored resumes, and prep you for tough interview questions—without inventing or exaggerating your experience.
* **If you're hiring or interviewing:** Turn incoming resumes into a consistent side-by-side scorecard that separates **proven results** from **unverified buzzwords**, helping your panel run fair, structured interviews anchored to how your team actually works.

---
## How It Works

1. **Capture Once:** Fill out a simple plain-text template with your real skills, metrics, and work style (or paste a job description and incoming resumes if you're hiring).
2. **Target & Calibrate:** Upload your profile and a target role into your favorite AI chat alongside `CAREERCRUCIBLE_PLAN.md` (and any saved preferences or team profiles).
3. **Generate High-Signal Outputs:** Get honest fit scores, skill-gap roadmaps, tailored `.docx` resumes, company culture briefs, or calibrated interview guides.

### The Closed-Loop Career Flywheel

Rather than acting as a single-use resume writer, CareerCrucible carries one plain-text source of truth across your entire career—and connects both sides of the hiring table:

```mermaid
flowchart LR
    YAML[("Plain-Text YAML Spine<br/>Skills • STAR Proof • Work Style")]
    Entry["1. Entry & Translation<br/>Students, Career Changers<br/>& Experienced ICs"]
    Hiring["2. Two-Sided Hiring<br/>Job Seekers ↔ Hiring Panels<br/>(Shared Proof & Rubrics)"]
    Growth["3. Post-Hire Growth<br/>Onboarding, Reviews,<br/>Promotions & Team Health"]

    YAML <--> Entry
    Entry --> Hiring
    Hiring ==>|"Hired"| Growth
    Growth -. "Updated Telemetry" .-> YAML

    classDef yaml fill:#fefcbf,stroke:#d69e2e,stroke-width:2.5px,color:#744210,font-weight:bold
    classDef entry fill:#edf2f7,stroke:#4a5568,stroke-width:2px,color:#1a202c
    classDef hiring fill:#e6f4ea,stroke:#2f855a,stroke-width:2px,color:#1c4532
    classDef growth fill:#e8f1fb,stroke:#2b6cb0,stroke-width:2px,color:#1a365d

    class YAML yaml
    class Entry entry
    class Hiring hiring
    class Growth growth
```

* **Start Where You Are:** Translate college coursework, career pivots, or years of engineering work into the same structured YAML templates—without installing any software.
* **Align Both Sides of Hiring:** Candidates score role and culture fit before applying, while hiring managers and panels evaluate applicants against real team norms instead of buzzwords.
* **Keep Growing After Day One:** Carry the exact same files forward into *"How to Work With Me"* team charters, continuous win logging, squad bus-factor audits, and promotion packets.

*(Explore the full system diagrams in [`docs/architecture/README.md`](docs/architecture/README.md) and all 46 actor workflows in [`docs/usecases/README.md`](docs/usecases/README.md).)*

---

## Choose Your Track


## Choose Your Track

### Candidate Track: For Job Seekers & Students (`candidate/`)
* **Quick-Start Guide:** [`candidate/candidate_quickstart.md`](candidate/candidate_quickstart.md) — Get up and running in 15 minutes (includes guidance for college students and career changers).
* **Session Control & Prompts:** [`candidate/candidate_handoff_plan.md`](candidate/candidate_handoff_plan.md) — Copy-paste prompts for job discovery, pre-application company briefs, dual-axis fit scoring, skill-gap upskilling syllabi, tailored `.docx` resumes, and gap-targeted interview prep.

```mermaid
flowchart LR
    subgraph Inputs["Your Inputs"]
        direction TB
        A_In1["Core Resume & Skills\n(1_core_resume.yaml)"]
        A_In2["Leadership & STAR Stories\n(2_leadership_and_star.yaml)"]
        A_In3["Target Job Description &\nCompany Name"]
    end

    A_Ctx["Saved Preferences\n(candidate_handoff_plan.md)"]

    A_Orch(["CareerCrucible Orchestrator\n• Evidence-Over-Keywords\n• Conflict Check"])

    subgraph Outputs["Candidate Deliverables"]
        direction TB
        A_Out1["Dual-Axis Fit Score &\nCompany Culture Brief"]
        A_Out2["Skill-Gap Analysis &\nUpskilling Syllabus"]
        A_Out3["Tailored .docx Resume &\nGap-Targeted Interview Prep"]
    end

    Inputs --> A_Orch
    A_Ctx -. "Layer & Override" .-> A_Orch
    A_Orch --> Outputs
```

### Hiring Panel Track: For Hiring Managers & Interview Panels (`interviewer/`)
* **Hiring Panel Guide:** [`interviewer/hiring_panel_guide.md`](interviewer/hiring_panel_guide.md) — Capture how your team actually works, normalize incoming resumes with blind review, rank applicants on proven evidence, and generate 4-tier interview guides with calibrated `1–5` scoring rubrics.

```mermaid
flowchart LR
    subgraph Inputs["Hiring Inputs"]
        direction TB
        B_In1["Target Role Description"]
        B_In2["Incoming Candidate\nResumes"]
    end

    B_Ctx["Team Operating Profile\n(team_operating_profile.yaml)"]

    B_Orch(["CareerCrucible Orchestrator\n• Blind Review Mode\n• Proof vs. Buzzwords"])

    subgraph Outputs["Hiring Panel Deliverables"]
        direction TB
        B_Out1["Normalized Candidate\nEvidence Profiles"]
        B_Out2["Dual-Axis Candidate\nRanking Matrix"]
        B_Out3["4-Tier Calibrated\nInterview Guide & Rubric"]
    end

    Inputs --> B_Orch
    B_Ctx -. "Layer & Override" .-> B_Orch
    B_Orch --> Outputs
```

> **How to Run It:** Works out of the box in any web AI chat (upload `CAREERCRUCIBLE_PLAN.md` + your YAML files) or automatically inside AI coding agents (**Claude Code**, **OpenAI Codex**, **Cursor**, **Windsurf**, and **Agent Skills** tools) via `SKILL.md`, `AGENTS.md`, and `CLAUDE.md`.

---

## Why CareerCrucible?

1. **Write Your Career Story Once, Reuse It Everywhere:** Store your verified skills, project metrics, and interview stories in simple, human-readable text files (YAML) instead of juggling dozens of outdated Word resumes.
2. **Real Proof Over Buzzwords (With Honest Feedback):** CareerCrucible won't let AI claim you're an expert in a skill unless you have a real project or metric to back it up. It also enforces candid, level-headed advice—giving you honest trade-offs and blind spots instead of empty flattery.
3. **Two-Way Technical & Culture Fit:** Evaluates both **what you can do** (technical/domain skills) and **how you work** (communication, collaboration, and team norms) so candidates and companies find genuine alignment.
4. **Mix-and-Match Context Without Losing Control:** Combine your base career profile with target job descriptions, company research, or custom formatting rules—with built-in checks that flag contradictions before generating anything.
5. **Works With Any AI—No Coding or Installs Required:** Everything runs on plain text and Markdown. Copy-paste or upload files into any web AI chat, coding assistant, or offline corporate intranet model with zero setup.

---

## Beyond Job Hunting & Extended Guides (`docs/`)

```mermaid
flowchart LR
    subgraph Inputs["Source Inputs"]
        direction TB
        C_In1["Career & Narrative Files\n(Files 1, 2 & 3)"]
        C_In2["Team Skill Blocks or\n5–15 Public Job Postings"]
    end

    C_Ctx["Role Ladders & Org\nBenchmark Overlays"]

    C_Orch(["CareerCrucible Orchestrator\n• Zero-PII Mode\n• Evidence & Scope Audit"])

    subgraph Outputs["Org & Market Deliverables"]
        direction TB
        C_Out1["Promotion Packets &\nScope Evolution Briefs"]
        C_Out2["Team Bus-Factor Matrix &\n'How to Work With Me' Bios"]
        C_Out3["Zero-PII Market\nBenchmark & Roadmap"]
    end

    Inputs --> C_Orch
    C_Ctx -. "Layer & Override" .-> C_Orch
    C_Orch --> Outputs
```

| Guide | What It Covers |
| :--- | :--- |
| [`docs/architecture/README.md`](docs/architecture/README.md) | **System & Lifecycle Architecture**—end-to-end macro workflow, foundation layering, hiring calibration topology, and post-hire growth architecture. |
| [`docs/usecases/README.md`](docs/usecases/README.md) | **Actor & Use Case Catalog**—quantifiable inventory of 46 actor behaviors, lifecycle flowcharts, two-sided interview intersections, and backlog gaps. |
| [`docs/beyond-job-hunting.md`](docs/beyond-job-hunting.md) | Performance reviews, promotion packets, *"How to Work With Me"* team charters, squad bus-factor audits, and role-evolution audits. |
| [`docs/market-benchmarking.md`](docs/market-benchmarking.md) | **Zero-PII Market Benchmarking**—paste 5–15 public job postings to see what skills employers actually require without uploading a personal resume. |
| [`docs/air-gapped-deployments.md`](docs/air-gapped-deployments.md) | Running CareerCrucible on local LLMs (Ollama, vLLM, LM Studio) or restricted corporate intranet environments with no internet access. |

---

## Repository Structure

> **New here?** Don't let the folder tree intimidate you—you only ever need to touch the starter templates in `shared/` and the guide in either `candidate/` or `interviewer/`.

```text
careercrucible/
├── README.md                          # Overview, quick-start tracks, and workflow diagrams
├── CAREERCRUCIBLE_PLAN.md             # Master session orchestrator & conflict-resolution rules
├── SKILL.md                           # Agent Skills standard entrypoint
├── AGENTS.md                          # Cross-tool agent entrypoint (Codex, Cursor, Windsurf)
├── CLAUDE.md                          # Claude Code project entrypoint
├── maintainer_handoff_plan.md         # Maintainer roadmap, issue taxonomy & release hygiene
├── LICENSE                            # Repository license
├── shared/                            # Starter plain-text templates (copy & fill out once)
│   ├── 1_core_resume_template.yaml
│   ├── 2_leadership_and_star_template.yaml
│   └── 3_narratives_and_profiles_template.yaml
├── candidate/                         # Candidate Track: Job seeker & student workflows
│   ├── candidate_quickstart.md
│   └── candidate_handoff_plan.md
├── interviewer/                       # Hiring Panel Track: Interview calibration workflows
│   └── hiring_panel_guide.md
├── docs/                              # Extended Track: Org workflows, benchmarking & air-gapped guides
│   ├── beyond-job-hunting.md
│   ├── market-benchmarking.md
│   ├── air-gapped-deployments.md
│   ├── architecture/                  # System & Macro Lifecycle Architecture Diagrams
│   │   ├── README.md
│   │   ├── careercrucible_foundation_architecture.md
│   │   ├── careercrucible_hiring_architecture.md
│   │   ├── careercrucible_macro_architecture.md
│   │   └── careercrucible_post_hire_architecture.md
│   └── usecases/                      # Actor & Use Case Catalog (6 actors, 46 cases & flowcharts)
│       ├── README.md
│       ├── application_user.md
│       ├── candidate.md
│       ├── student_applicant.md
│       ├── hiring_manager.md
│       ├── interview_panel.md
│       └── employee.md
└── examples/                          # Complete, ready-to-test sample datasets
    ├── alex-taylor/                   # Experienced Staff Platform & DevSecOps Engineer
    └── student-entry-level/           # Computer Science junior / internship applicant

```

---

## 🚧 Tech-Savvy Jargon Zone (For Engineers, Architects & AI Enthusiasts)

*Made it past the plain-English overview and want to know how the underlying engine actually enforces determinism, prevents LLM hallucinations, and layers context? Here is what's happening under the hood:*

* **Declarative YAML Schema Separation:** Decouples structured capability facts (`1_core_resume.yaml`), behavioral telemetry and STAR proof points (`2_leadership_and_star.yaml`), and persona narratives (`3_narratives_and_profiles.yaml`) from downstream document rendering.
* **Deterministic Context Layering (`CAREERCRUCIBLE_PLAN.md`):** Supports additive merging of base schemas, user-customized handoff plans, and role-specific overlays—halting generation to surface explicit conflict diffs whenever user overrides collide with baseline constraints (`max_pages`, `max_words_per_bullet`, or title integrity rules).
* **Evidence-Over-Keywords & Anti-Sycophancy Guardrails:** Enforces hard provenance rules (`weight >= 4` skills require metric-backed evidence bullets) alongside the **`Acknowledge → Ground → Calibrate`** candor protocol to suppress LLM flattery and surface scope gaps upfront.
* **Hierarchical Competency Resolution:** Supports nested `{core, complementary}` competency graphs in `2_leadership_and_star.yaml`—projecting concise top-level headlines onto resumes while deterministically expanding mapped sub-competencies for cover letters, dual-axis fit scoring, and 4-tier interview diagnostics.
* **Zero-Dependency Air-Gapped Portability:** Pure UTF-8 YAML and Markdown with zero Python/Node package dependencies, external API calls, or build steps—engineered to run deterministically on local weights (7B–70B+) inside isolated corporate enclaves.

---

## Contributing & Acknowledgments

* **Contributing & Feedback:** Found a prompt edge case, want to share an idea, or have a question? Open a plain-English report via our single-step issue form (`.github/ISSUE_TEMPLATE/issue.yml`—no YAML or label formatting required; maintainers apply `concept` or `work-item` labels during triage) or start a thread in **GitHub Discussions**.
* **Acknowledgments:** Created and architected by [Jeremiah Stacey](https://github.com).

---
**Release Baseline:** `dev`