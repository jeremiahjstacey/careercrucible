# CareerCrucible

**A career catalyst and hiring calibration toolkit that turns real work history into tailored job applications, company briefs, and calibrated hiring scorecards—powered by zero-install, reusable plain-text templates that work with any AI.**

---

## What Is CareerCrucible?

Most people keep their career history trapped in static Word documents that have to be painfully rewritten for every job application—and most hiring teams end up screening resumes based on buzzwords rather than real proof.

**CareerCrucible fixes both sides of that problem without requiring you to install any software:**

* **If you're advancing your career or job hunting:** Organize your real accomplishments, metrics, and work style once into simple plain-text templates. From there, any AI assistant (ChatGPT, Claude, Gemini, or local models) can score how well you fit a job, spot skill gaps, research company culture, build tailored resumes, and prep you for tough interview questions—without inventing or exaggerating your experience.
* **If you're hiring or interviewing:** Turn incoming resumes into a consistent side-by-side scorecard that separates **proven results** from **unverified buzzwords**, helping your panel run fair, structured interviews anchored to how your team actually works.

### How It Works
1. **Capture Once:** Fill out a simple template with your real skills, metrics, and work style (or paste a job description and incoming resumes if you're hiring).
2. **Target & Calibrate:** Upload your profile and a target role into your favorite AI chat alongside [`CAREERCRUCIBLE_PLAN.md`](CAREERCRUCIBLE_PLAN.md).
3. **Generate High-Signal Outputs:** Get honest fit scores, skill-gap roadmaps, tailored resumes, company briefs, or calibrated interview guides.

```mermaid
flowchart LR
    subgraph Inputs["1. Plain-Text Inputs (shared/)"]
        I1["Core Resume & Skills\n(1_core_resume.yaml)"]
        I2["Leadership & STAR Stories\n(2_leadership_and_star.yaml)"]
        I3["Work Style & Team Bios\n(3_narratives_and_profiles.yaml)"]
        I4["Target JDs, Resumes\nor Public Postings"]
    end

    Orch{"CareerCrucible\nSession Orchestrator\n(CAREERCRUCIBLE_PLAN.md)\n• Evidence-Over-Keywords\n• Conflict Resolution"}

    subgraph TrackA["Track A: Job Seekers & Students"]
        A1["Dual-Axis Fit Score\n& Company Briefs"]
        A2["Skill-Gap Analysis &\nUpskilling Syllabus"]
        A3["Tailored Resumes &\nGap-Targeted Prep"]
    end

    subgraph TrackB["Track B: Hiring Panels"]
        B1["Blind Normalization\n(Proof vs. Buzzwords)"]
        B2["Dual-Axis Candidate\nRanking Matrix"]
        B3["4-Tier Calibrated\nInterview Guides"]
    end

    subgraph TrackC["Track C: Org & Benchmarking"]
        C1["Promotion Packets &\nScope Audits"]
        C2["Team Skill Matrix &\nOnboarding Bios"]
        C3["Zero-PII Market\nBenchmarking"]
    end

    Inputs --> Orch
    Orch --> TrackA
    Orch --> TrackB
    Orch --> TrackC
```

---

## Choose Your Track

* **For Job Seekers & Students (`candidate/`)** — Score job fit, spot skill gaps, discover free upskilling resources, tailor `.docx` resumes, and simulate gap-targeted interviews from your structured career profile.
  * Start here: [`candidate/candidate_quickstart.md`](candidate/candidate_quickstart.md) | [`candidate/candidate_handoff_plan.md`](candidate/candidate_handoff_plan.md)
* **For Hiring Managers & Interview Panels (`interviewer/`)** — Rank applicants objectively using real proof instead of resume buzzwords, calibrate external company perception, and generate structured verification interview guides.
  * Start here: [`interviewer/hiring_panel_guide.md`](interviewer/hiring_panel_guide.md)

> **Quick Start in Any AI Chat or Coding Assistant:**
> * **Web Chat (ChatGPT, Gemini, Claude):** Upload [`CAREERCRUCIBLE_PLAN.md`](CAREERCRUCIBLE_PLAN.md) at the start of a fresh session to route your track, enforce guardrails, and safely combine multiple files.
> * **Coding Assistants (Claude Code, Codex, Cursor, Copilot):** Root entry points [`SKILL.md`](SKILL.md), [`AGENTS.md`](AGENTS.md), and [`CLAUDE.md`](CLAUDE.md) load the workflow automatically when you open the folder.

---

## Why CareerCrucible?

1. **Write Your Career Story Once, Reuse It Everywhere:** Store your verified skills, project metrics, and interview stories in simple, human-readable text files (YAML) instead of juggling dozens of outdated Word resumes.
2. **Real Proof Over Buzzwords (With Honest Feedback):** CareerCrucible won't let AI claim you're an expert in a skill unless you have a real project or metric to back it up. It also enforces candid, level-headed advice—giving you honest trade-offs and blind spots instead of empty flattery.
3. **Two-Way Technical & Culture Fit:** Evaluates both **what you can do** (technical/domain skills) and **how you work** (communication, collaboration, and team norms) so candidates and companies find genuine alignment.
4. **Mix-and-Match Context Without Losing Control:** Combine your base career profile with target job descriptions, company research, or custom formatting rules—with built-in checks that flag contradictions before generating anything.
5. **Works With Any AI—No Coding or Installs Required:** Everything runs on plain text and Markdown. Copy-paste or upload files into any web AI chat, coding assistant, or offline corporate intranet model with zero setup. See [`docs/air-gapped-deployments.md`](docs/air-gapped-deployments.md).

---

## Beyond Job Hunting & Extended Guides

The same reusable career profile also powers internal growth, team alignment, and market research:

* **[Beyond Job Hunting (`docs/beyond-job-hunting.md`)](docs/beyond-job-hunting.md)** — Performance reviews & promotion packets, *"How to Work With Me"* team onboarding bios, team skill-matrix & bus-factor audits, calibrating job requisitions, and **role evolution / ground-truth job description audits**.
* **[Zero-PII Market Benchmarking (`docs/market-benchmarking.md`)](docs/market-benchmarking.md)** — Explore industry demand and build a weighted `market_benchmark.yaml` from public job postings without uploading any personal information.
* **[Air-Gapped & Intranet Deployments (`docs/air-gapped-deployments.md`)](docs/air-gapped-deployments.md)** — Tips for running **CareerCrucible** on restricted corporate networks, offline local LLMs, and high-privacy environments.

---

## Repository Structure

*New here? Don't let the folder tree intimidate you—you only ever need to touch the templates in `shared/` and the guide in either `candidate/` or `interviewer/`.*

```text
careercrucible/
├── README.md                                  # Overview, track selector & extended documentation links
├── CAREERCRUCIBLE_PLAN.md                     # LLM session orchestrator, track router & additive conflict rules
├── SKILL.md                                   # Cross-agent skill discovery wrapper
├── AGENTS.md                                  # Automatic boot entry point for coding agents (Codex/Cursor/Copilot)
├── CLAUDE.md                                  # Automatic boot entry point for Claude Code
├── maintainer_handoff_plan.md                 # Opt-in maintainer overlay for backlog triage & symmetry audits
├── LICENSE                                    # MIT License
├── .github/
│   └── ISSUE_TEMPLATE/                        # Structured feedback.yml, concept.yml & work-item.yml forms
├── shared/
│   ├── 1_core_resume_template.yaml            # Weighted skills, upskilling tracker, experience & evidence rules
│   ├── 2_leadership_and_star_template.yaml    # Competencies, leadership style, guiding philosophy & STAR stories
│   └── 3_narratives_and_profiles_template.yaml # Team role bio, "How to Work With Me" & LinkedIn copy
├── candidate/
│   ├── candidate_quickstart.md                # 15-minute onboarding + student & career-changer guide
│   └── candidate_handoff_plan.md              # Session guardrails, upload matrix & candidate prompts
├── interviewer/
│   └── hiring_panel_guide.md                  # Blind-evaluation rules, 4-tier evidence diagnostics & rubrics
├── docs/
│   ├── beyond-job-hunting.md                  # Performance reviews, team bios, skill-matrix audits & requisitions
│   ├── market-benchmarking.md                 # Zero-PII industry skill exploration & role benchmarking
│   └── air-gapped-deployments.md              # Running CareerCrucible on offline/intranet LLMs & OPSEC boundaries
└── examples/
    ├── alex-taylor/                           # Experienced Senior/Principal Platform & DevSecOps Engineer demo
    └── student-entry-level/                   # College student / internship demo (no full-time work history)
```

---

## 🚧 Tech-Savvy Jargon Zone (For Engineers, Architects & AI Enthusiasts)

*Made it past the folder tree and want to know how the engine actually works under the hood? Welcome—here is the architectural spec without the training wheels:*

* **LLM-Native YAML Schema Architecture:** Decouples canonical career capability data (`1_core_resume.yaml`, `2_leadership_and_star.yaml`, `3_narratives_and_profiles.yaml`) from downstream prompt views, treating career state as modular, version-controlled configuration rather than static prose.
* **Evidence-Over-Keywords & Anti-Sycophancy Guardrails:** Enforces hard schema validation requiring any skill rated `weight >= 4` (`1–5` scale) to trace back to concrete `experience` or `open_source` metrics, paired with an **`Acknowledge → Ground → Calibrate`** directive to suppress LLM flattery and surface scope trade-offs.
* **Dual-Axis Fit & Gap Diagnostics:** Diffs candidate profiles (or blind-normalized applicant YAML) against target role specs and team operating profiles (`team_operating_profile.yaml`) to compute separate **Technical/Domain Fit (`0–100%`)** and **Work-Style/Cultural Alignment (`0–100%`)** scores alongside `1–5` anchored verification rubrics.
* **Deterministic Additive Context Layering:** Merges multi-file session uploads chronologically via [`CAREERCRUCIBLE_PLAN.md`](CAREERCRUCIBLE_PLAN.md), halts execution on constraint or weight contradictions, and prompts users with a deterministic `"Last-In"` override recommendation.
* **Zero-Dependency Air-Gapped Portability:** Pure YAML and Markdown execution with zero runtime dependencies (no Python, Node, LaTeX, or external APIs), enabling drop-in deployment across web chats, agentic IDEs (`SKILL.md`, `AGENTS.md`, `CLAUDE.md`), and isolated intranet models.

---

## Contributing & Feedback

CareerCrucible uses a lightweight, zero-friction intake process so you don't have to wrestle with complex formatting just to share an idea:

* **Share Quick Feedback or Friction (`feedback.yml`):** Hit a rough edge or have a plain-English improvement idea? [Open a Quick Feedback issue](https://github.com/jeremiahjstacey/careercrucible/issues/new?template=feedback.yml) — no YAML or commit prefixes required.
* **Propose an Exploratory Concept (`concept.yml`):** Want to discuss a larger workflow or schema addition before implementation? Use the [Concept or Exploratory Idea form](https://github.com/jeremiahjstacey/careercrucible/issues/new?template=concept.yml).
* **Submit a Scoped Work Item (`work-item.yml`):** Ready to propose a concrete guardrail, template, or documentation update? Use the [CareerCrucible Work Item form](https://github.com/jeremiahjstacey/careercrucible/issues/new?template=work-item.yml) (maintainers can also layer [`maintainer_handoff_plan.md`](maintainer_handoff_plan.md) during sessions).

---

## License

This project is licensed under the **MIT License** — see the [`LICENSE`](LICENSE) file for details.

## Acknowledgments & Co-Design

**CareerCrucible** was conceptualized and architected by Jeremiah Stacey—applying software engineering principles of single-source-of-truth data, modular schemas, and declarative guardrails to career management and technical interviewing—and iteratively co-designed with **Google's Gemini** to refine the YAML schema structure, two-sided candidate/interviewer workflows, and prompt templates.
