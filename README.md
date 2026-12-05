# CareerCrucible

**A career catalyst and hiring calibration toolkit that turns real work history into targeted job applications and fair interview scorecards—powered by zero-install, reusable plain-text templates that work with any AI.**

---

## What Is CareerCrucible?

Most people keep their career history trapped in static Word documents that have to be painfully rewritten for every job application—and most hiring teams end up screening resumes based on buzzwords rather than real proof.

**CareerCrucible solves both sides of that problem:**

* **For Career Growth & Job Hunting:** Organize your real accomplishments, metrics, and work style once. Use those reusable notes to score how well you fit a role, spot skill gaps, research company culture, build tailored resumes, and prep for tough interview questions—without inventing or exaggerating your experience.
* **For Hiring & Interviewing:** Turn incoming resumes into consistent side-by-side scorecards that separate **proven results** from **unverified buzzwords**, helping your panel run fair, structured interviews anchored to how your team actually works.

### How It Works (In 3 Simple Steps)
1. **Capture Once:** Fill out a simple template with your real skills, metrics, and work style (or paste a job description and resumes if you're hiring).
2. **Target & Calibrate:** Pair your profile with a target role or team profile using any AI assistant alongside `CAREERCRUCIBLE_PLAN.md`.
3. **Generate High-Signal Outputs:** Get honest fit scores, skill-gap roadmaps, tailored resumes, company briefs, or calibrated interview guides.

---

## Choose Your Track

**CareerCrucible** separates your career data (`shared/`) from the step-by-step guides that use it:

* **For Job Seekers & Students (`candidate/`)** — Turn your work or school history into a reusable profile, score job fit, spot skill gaps, discover free upskilling resources, tailor `.docx` resumes, and practice gap-targeted interviews.
  * Start here: [`candidate/candidate_quickstart.md`](candidate/candidate_quickstart.md) | [`candidate/candidate_handoff_plan.md`](candidate/candidate_handoff_plan.md)
* **For Hiring Managers & Interview Panels (`interviewer/`)** — Standardize incoming candidate resumes, rank applicants objectively using real proof instead of buzzwords, and generate calibrated verification interview guides.
  * Start here: [`interviewer/hiring_panel_guide.md`](interviewer/hiring_panel_guide.md)

> **Zero-Install Setup (Works With Any AI):**
> * **Web Chat (ChatGPT, Gemini, Claude):** Upload [`CAREERCRUCIBLE_PLAN.md`](CAREERCRUCIBLE_PLAN.md) at the start of a fresh session to guide your workflow, enforce quality rules, and combine multiple profile files safely.
> * **Coding & Agentic Environments (Claude Code, Codex, Cursor, Copilot):** Root entry points [`SKILL.md`](SKILL.md), [`AGENTS.md`](AGENTS.md), and [`CLAUDE.md`](CLAUDE.md) automatically load the workflow when you open the repository.

---

## Why CareerCrucible?

1. **Write Your Career Story Once, Reuse It Everywhere:** Store your verified skills, project metrics, and interview stories in simple, human-readable text files (YAML) instead of juggling dozens of outdated Word resumes.
2. **Real Proof Over Buzzwords (With Honest Feedback):** CareerCrucible won't let AI claim you're an expert in a skill unless you have a real project or metric to back it up. It also enforces candid, level-headed advice—giving you honest trade-offs and blind spots instead of empty flattery.
3. **Two-Way Technical & Culture Fit:** Evaluates both **what you can do** (technical/domain skills) and **how you work** (communication, collaboration, and team norms) so candidates and companies find genuine alignment.
4. **Mix-and-Match Context Without Losing Control:** Combine your base career profile with target job descriptions, company research, or custom formatting rules—with built-in checks that flag contradictions before generating anything.
5. **Works With Any AI—No Coding or Installs Required:** Everything runs on plain text and Markdown. Copy-paste or upload files into any web AI chat, coding assistant, or offline corporate intranet model with zero setup. See [`docs/air-gapped-deployments.md`](docs/air-gapped-deployments.md).

---

## Repository Structure

> **New here?** Don't let the folder tree intimidate you—you only ever need to touch the starter templates in `shared/` and the guide in either `candidate/` or `interviewer/`.

```text
careercrucible/
├── README.md                                  # Plain-language overview, track selector & technical appendix
├── CAREERCRUCIBLE_PLAN.md                     # AI session guide, track router & conflict-resolution rules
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

## Beyond Job Hunting & Extended Guides

Because **CareerCrucible** separates your career facts from the documents generated from them, the same profile files support several internal and exploratory workflows:

* **[Beyond Job Hunting (`docs/beyond-job-hunting.md`)](docs/beyond-job-hunting.md)** — Performance reviews & promotion packets, *"How to Work With Me"* team onboarding bios, team skill-matrix & bus-factor audits, calibrating job requisitions, and **role evolution / ground-truth job description audits**.
* **[Zero-PII Market Benchmarking (`docs/market-benchmarking.md`)](docs/market-benchmarking.md)** — Explore industry demand and build a weighted `market_benchmark.yaml` from public job postings without uploading personal information.
* **[Air-Gapped & Intranet Deployments (`docs/air-gapped-deployments.md`)](docs/air-gapped-deployments.md)** — Tips for running **CareerCrucible** on restricted corporate networks, offline local LLMs, and high-OPSEC environments.

---

## 🚧 Tech-Savvy Jargon Zone (For Engineers, Architects & AI Enthusiasts)

If you're here for the under-the-hood design patterns, **CareerCrucible** treats career management and technical interviewing as **declarative, version-controlled infrastructure**:

* **LLM-Native YAML Schema Architecture:** Decouples canonical career state (`1_core_resume.yaml`, `2_leadership_and_star.yaml`, `3_narratives_and_profiles.yaml`) from ephemeral presentation views (`.docx` resumes, cover letters, Confluence bios, and interviewer rubrics).
* **Evidence-Gated Weighting (`1–5` Scale):** Enforces an `evidence_over_keywords_rule` requiring `weight >= 4` competencies to be backed by verifiable metrics or project artifacts (`experience` or `open_source`), isolating unsupported claims as `unverified_claims` or capping them at `weight <= 3`.
* **Anti-Sycophancy & Calibration Guardrail (`Acknowledge → Ground → Calibrate`):** Suppresses uncritical LLM cheerleading across both tracks—anchoring strengths to verifiable evidence while explicitly surfacing scope gaps, trade-offs, and hiring risks.
* **Deterministic Additive Context Layering:** `CAREERCRUCIBLE_PLAN.md` merges chronological context files, executes pre-execution conflict audits across weights, page limits, and rubrics, halts on contradictions, and applies deterministic "Last-In" override recommendations.
* **Cross-Track Symmetry & Zero-Dependency Portability:** Maintains parallel candidate (`Track A`) and interviewer (`Track B`) diagnostics with zero runtime dependencies (no Python, Node, LaTeX, or external APIs required), making it natively portable to air-gapped local models (`Ollama`, `vLLM`, `LM Studio`).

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

**CareerCrucible** was conceptualized and archected by Jeremiah Stacey—applying software engineering principles of single-source-of-truth data, modular schemas, and declarative guardrails to career management and technical interviewing—and iteratively co-designed with **Google's Gemini** to refine the YAML schema structure, two-sided candidate/interviewer workflows, and prompt templates.
