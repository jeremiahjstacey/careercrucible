# CareerCrucible

**A career catalyst and hiring calibration toolkit that helps job seekers target the right roles with verified proof and helps hiring teams evaluate true technical and cultural fit—powered by zero-install, reusable plain-text templates that work with any AI.**

---

## What Is CareerCrucible?

Most people keep their career history trapped in static Word documents that have to be painfully rewritten for every job application—and most hiring teams end up screening resumes based on buzzwords rather than real proof.

**CareerCrucible solves both sides of that problem without requiring you to install any software:**

* **If you are advancing your career or job hunting:** Organize your real accomplishments, metrics, and work style once into simple plain-text templates. From there, any AI assistant (ChatGPT, Claude, Gemini, or local models) can score how well you fit a job, spot skill gaps, research company culture, build tailored resumes, and prep you for tough interview questions—without inventing or exaggerating your experience.
* **If you are hiring or interviewing:** Turn incoming resumes into a consistent side-by-side scorecard that separates **proven results** from **unverified buzzwords**, helping your panel run fair, structured interviews anchored to how your team actually works.

### How It Works

1. **Capture Once:** Fill out a simple template with your real skills, metrics, and work style (or paste a job description and resumes if you are hiring).
2. **Target & Calibrate:** Upload your profile and a target role into your favorite AI chat alongside `CAREERCRUCIBLE_PLAN.md` (plus any saved custom preferences or team operating profiles).
3. **Generate High-Signal Outputs:** Get honest fit scores, skill-gap roadmaps, tailored resumes, company briefs, or calibrated interview guides.

```mermaid
flowchart TD
    subgraph TopInputs[" "]
        direction LR
        subgraph Inputs["1. Base Inputs (shared/)"]
            I1["Core Resume & Skills\n(1_core_resume.yaml)"]
            I2["Leadership & STAR Stories\n(2_leadership_and_star.yaml)"]
            I3["Work Style & Team Bios\n(3_narratives_and_profiles.yaml)"]
            I4["Target JDs, Resumes\nor Public Postings"]
        end

        subgraph UserCtx["2. Saved User Context & Overlays (Reusable)"]
            U1["Custom Candidate Plan\n(candidate_handoff_plan.md)"]
            U2["Team Operating Profile\n(team_operating_profile.yaml)"]
            U3["Role Overlays &\nMarket Benchmarks"]
        end
    end

    Orch{"CareerCrucible Session Orchestrator\n(CAREERCRUCIBLE_PLAN.md)\n• Evidence-Over-Keywords Guardrail\n• Additive Layering & Conflict Check"}

    subgraph BottomTracks[" "]
        direction LR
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
    end

    Inputs --> Orch
    UserCtx -. "Layer & Override" .-> Orch
    Orch --> TrackA
    Orch --> TrackB
    Orch --> TrackC

    style TopInputs fill:none,stroke:none
    style BottomTracks fill:none,stroke:none
```

---

## Choose Your Track

**CareerCrucible** separates your structured career facts (`shared/`) from the step-by-step workflows that use them:

* **For Job Seekers & Students (`candidate/`)** — Organize your work or academic history into a weighted profile (`1–5`), score job fit, spot skill gaps, discover free learning resources, tailor `.docx` resumes, and practice gap-targeted interviews.
  * Start here: [`candidate/candidate_quickstart.md`](candidate/candidate_quickstart.md) | [`candidate/candidate_handoff_plan.md`](candidate/candidate_handoff_plan.md)
* **For Hiring Managers & Interview Panels (`interviewer/`)** — Standardize incoming candidate resumes into a consistent side-by-side comparison, rank applicants objectively by requiring real proof over buzzwords, and generate calibrated interview guides.
  * Start here: [`interviewer/hiring_panel_guide.md`](interviewer/hiring_panel_guide.md)

> **Quick Start in Any AI Chat or Coding Assistant:**
> * **Web Chat (ChatGPT, Gemini, Claude):** Upload [`CAREERCRUCIBLE_PLAN.md`](CAREERCRUCIBLE_PLAN.md) at the start of a fresh session to guide your workflow, enforce accuracy rules, and safely combine multiple files.
> * **Coding Assistants (Claude Code, Codex, Cursor, Copilot):** Root entry points [`SKILL.md`](SKILL.md), [`AGENTS.md`](AGENTS.md), and [`CLAUDE.md`](CLAUDE.md) automatically load the orchestrator when you open the repository.

---

## Why CareerCrucible?

1. **Write Your Career Story Once, Reuse It Everywhere:** Store your verified skills, project metrics, and interview stories in simple, human-readable text files (YAML) instead of juggling dozens of outdated Word resumes.
2. **Real Proof Over Buzzwords (With Honest Feedback):** CareerCrucible will not let AI claim you are an expert in a skill unless you have a real project or metric to back it up. It also enforces candid, level-headed advice—giving you honest trade-offs and blind spots instead of empty flattery.
3. **Two-Way Technical & Culture Fit:** Evaluates both **what you can do** (technical/domain skills) and **how you work** (communication, collaboration, and team norms) so candidates and companies find genuine alignment.
4. **Mix-and-Match Context Without Losing Control:** Combine your base career profile with target job descriptions, company research, or custom formatting rules—with built-in checks that flag contradictions before generating anything.
5. **Works With Any AI—No Coding or Installs Required:** Everything runs on plain text and Markdown. Copy-paste or upload files into any web AI chat, coding assistant, or offline corporate intranet model with zero setup. See [`docs/air-gapped-deployments.md`](docs/air-gapped-deployments.md).

---

## Beyond Job Hunting & Extended Guides

Because **CareerCrucible** keeps your core achievements separate from individual resumes, you can reuse the exact same notes for workplace growth and industry research:

* **[Beyond Job Hunting (`docs/beyond-job-hunting.md`)](docs/beyond-job-hunting.md)** — Build promotion packets, create *"How to Work With Me"* team onboarding pages, spot team skill gaps before someone goes on vacation, calibrate job postings, and audit how your role has grown beyond your original job description.
* **[Zero-PII Market Benchmarking (`docs/market-benchmarking.md`)](docs/market-benchmarking.md)** — Paste 5–15 public job postings to see what skills employers actually want most and build a free learning plan—without uploading any personal information.
* **[Air-Gapped & Intranet Deployments (`docs/air-gapped-deployments.md`)](docs/air-gapped-deployments.md)** — Guide for running **CareerCrucible** on locked-down corporate networks or offline local AI models with no internet access.

---

## Repository Structure

> **New here?** Don't let the folder tree intimidate you—you only ever need to touch the templates in `shared/` and the guide in either `candidate/` or `interviewer/`.

```text
careercrucible/
├── README.md                                  # Overview, track selector & extended documentation links
├── CAREERCRUCIBLE_PLAN.md                     # AI session orchestrator, track router & conflict rules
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
│   └── candidate_handoff_plan.md              # Session rules, upload cheat sheet & copy-paste candidate prompts
├── interviewer/
│   └── hiring_panel_guide.md                  # Blind-review rules, evidence diagnostics & interview rubrics
├── docs/
│   ├── beyond-job-hunting.md                  # Performance reviews, team bios, skill-matrix audits & requisitions
│   ├── market-benchmarking.md                 # Zero-PII industry skill exploration & role benchmarking
│   └── air-gapped-deployments.md              # Running CareerCrucible on offline/intranet AI models
└── examples/
    ├── alex-taylor/                           # Experienced Senior/Principal Platform & DevSecOps Engineer demo
    └── student-entry-level/                   # College student / internship demo (no full-time work history)
```

---

## Contributing & Feedback

CareerCrucible uses a lightweight, zero-friction intake process so you do not have to wrestle with complex formatting just to share an idea:

* **Share Quick Feedback or Friction (`feedback.yml`):** Hit a rough edge or have a plain-English improvement idea? [Open a Quick Feedback issue](https://github.com/jeremiahjstacey/careercrucible/issues/new?template=feedback.yml) — no YAML or commit prefixes required.
* **Propose an Exploratory Concept (`concept.yml`):** Want to discuss a larger workflow or schema addition before implementation? Use the [Concept or Exploratory Idea form](https://github.com/jeremiahjstacey/careercrucible/issues/new?template=concept.yml).
* **Submit a Scoped Work Item (`work-item.yml`):** Ready to propose a concrete guardrail, template, or documentation update? Use the [CareerCrucible Work Item form](https://github.com/jeremiahjstacey/careercrucible/issues/new?template=work-item.yml) (maintainers can also layer [`maintainer_handoff_plan.md`](maintainer_handoff_plan.md) during sessions).

---

## 🚧 Tech-Savvy Jargon Zone (For Engineers, Architects & AI Enthusiasts)

*Skipped the plain-English overview above? Here is what is happening under the hood:*

* **Declarative YAML Schema Modularity (`shared/`):** Decouples canonical career evidence (`1_core_resume.yaml`), hierarchical competency taxonomies (`{core, complementary}` in `2_leadership_and_star.yaml`), and collaboration interfaces (`3_narratives_and_profiles.yaml`) from ephemeral downstream views (`.docx` resumes, cover letters, Confluence pages, and interviewer rubrics).
* **Evidence-Over-Keywords Guardrail (`weight >= 4` Gate):** Prevents LLM hallucination and keyword inflation by requiring every skill rated `weight >= 4` (on a `1–5` scale) to trace back to a quantified metric or verifiable artifact in `experience` or `open_source`. Unsupported claims are quarantined as `unverified_claims`.
* **Deterministic Context Layering & Conflict Resolution (`CAREERCRUCIBLE_PLAN.md`):** Supports additive multi-file composition in chronological load order with a pre-execution conflict audit. Any contradiction across skill weights, layout constraints (`max_pages`, `max_words_per_bullet`), or rubric criteria triggers a mandatory execution halt with a deterministic **Last-In override bias** (subject to hard guardrails).
* **Anti-Sycophancy & Expectation Calibration (`Acknowledge → Ground → Calibrate`):** Suppresses uncritical LLM flattery across both candidate and interviewer tracks—pairing evidence-grounded strengths with explicit trade-offs, scope deltas, and external perception checks.
* **Zero-Dependency, Air-Gapped Portability:** Pure Markdown and YAML with zero runtime dependencies (no Python, Node.js, LaTeX, or external API calls), making the framework natively portable across web LLM interfaces, agentic IDEs (`SKILL.md`, `AGENTS.md`, `CLAUDE.md`), and disconnected intranet models (`7B–14B+`).

---

## License

This project is licensed under the **MIT License** — see the [`LICENSE`](LICENSE) file for details.

## Acknowledgments & Co-Design

**CareerCrucible** was conceptualized and architected by Jeremiah Stacey—applying software engineering principles of single-source-of-truth data, modular schemas, and declarative guardrails to career management and technical interviewing—and iteratively co-designed with **Google's Gemini** to refine the YAML schema structure, two-sided candidate/interviewer workflows, and prompt templates.
