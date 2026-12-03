# SkillSpec

A lightweight, zero-install, **LLM-native YAML framework** that turns unstructured resumes and job descriptions into structured skill and evidence profiles—for both **job seekers** and **hiring teams**.

---

## Choose Your Track

**SkillSpec** separates structured career data (`shared/`) from the workflows that consume it:

> **Quick Start in Any LLM:** Upload [`SKILLSPEC_PLAN.md`](SKILLSPEC_PLAN.md) at the start of any fresh chat session to automatically route your track, enforce universal guardrails, and safely layer multiple YAML or custom plan files with deterministic conflict prompts.

* **For Job Seekers & Students (`candidate/`)** — Normalize your work or academic history into weighted YAML (`1–5`), score job fit, spot skill gaps, discover free upskilling resources, tailor `.docx` resumes, and simulate gap-targeted interviews.
  * Start here: [`candidate/candidate_quickstart.md`](candidate/candidate_quickstart.md) | [`candidate/candidate_handoff_plan.md`](candidate/candidate_handoff_plan.md)
* **For Hiring Managers & Interview Panels (`interviewer/`)** — Normalize incoming candidate resumes into a consistent schema, rank candidates objectively using an **Evidence-Over-Keywords** guardrail, and generate calibrated verification interview guides.
  * Start here: [`interviewer/hiring_panel_guide.md`](interviewer/hiring_panel_guide.md)

---

## Why SkillSpec?

1. **Single Source of Truth:** Store verified skills, metrics, and STAR stories once in clean YAML instead of rewriting static Word documents for every role.
2. **Evidence-Over-Keywords Guardrail:** Requires skills rated `weight >= 4` to be backed by concrete metrics or project outcomes—helping candidates self-audit their resumes and helping interviewers separate real practitioners from keyword stuffers.
3. **Two-Sided Fit & Gap Intelligence:** Diff candidate profiles against target role specs to calculate match ratings, uncover missing competencies, and generate targeted interview questions.
4. **Deterministic Context Layering:** Layer base YAML profiles with role-specific overlays or customized handoff plans (`SKILLSPEC_PLAN.md`) using additive merging and explicit conflict resolution.
5. **Zero-Install & Air-Gapped Ready:** Works in any web LLM chat or offline intranet model with plain YAML and Markdown—no Python, Node, LaTeX, or external APIs required. See [`docs/air-gapped-deployments.md`](docs/air-gapped-deployments.md).

---

## Repository Structure

```text
skillspec/
├── README.md                                  # Overview, track selector & extended documentation links
├── SKILLSPEC_PLAN.md                          # LLM session orchestrator, track router & additive conflict rules
├── LICENSE                                    # MIT License
├── shared/
│   ├── 1_core_resume_template.yaml            # Weighted skills, upskilling tracker, experience & evidence rules
│   ├── 2_leadership_and_star_template.yaml    # Competencies, leadership style, guiding philosophy & STAR stories
│   └── 3_narratives_and_profiles_template.yaml # Team role bio, "How to Work With Me" & LinkedIn copy
├── candidate/
│   ├── candidate_quickstart.md                # 15-minute onboarding + student & career-changer guide
│   └── candidate_handoff_plan.md              # Session guardrails, upload matrix & candidate prompts
├── interviewer/
│   └── hiring_panel_guide.md                  # Blind-evaluation rules, 3-tier evidence diagnostics & rubrics
├── docs/
│   ├── beyond-job-hunting.md                  # Performance reviews, team bios, skill-matrix audits & requisitions
│   ├── market-benchmarking.md                 # Zero-PII industry skill exploration & role benchmarking
│   └── air-gapped-deployments.md              # Running SkillSpec on offline/intranet LLMs & OPSEC boundaries
└── examples/
    ├── alex-taylor/                           # Experienced Senior/Principal Platform & DevSecOps Engineer demo
    └── student-entry-level/                   # College student / internship demo (no full-time work history)
```

---

## Beyond Job Hunting & Extended Guides

Because **SkillSpec** decouples structured capability data from generated views, the same YAML files support several organizational and exploratory workflows:

* **[Beyond Job Hunting (`docs/beyond-job-hunting.md`)](docs/beyond-job-hunting.md)** — Performance reviews & promotion packets, *"How to Work With Me"* team onboarding bios, team skill-matrix & bus-factor audits, calibrating job requisitions, and **role evolution / ground-truth job description audits**.
* **[Zero-PII Market Benchmarking (`docs/market-benchmarking.md`)](docs/market-benchmarking.md)** — Explore industry demand and build a weighted `market_benchmark.yaml` from public job postings without uploading personal information.
* **[Air-Gapped & Intranet Deployments (`docs/air-gapped-deployments.md`)](docs/air-gapped-deployments.md)** — Tips for running **SkillSpec** on restricted corporate networks, offline local LLMs, and high-OPSEC environments.

---

## License

This project is licensed under the **MIT License** — see the [`LICENSE`](LICENSE) file for details.

## Acknowledgments & Co-Design

**SkillSpec** was conceptualized and architected by Jeremiah Stacey—applying software engineering principles of single-source-of-truth data, modular schemas, and declarative guardrails to career management and technical interviewing—and iteratively co-designed with **Google's Gemini** to refine the YAML schema structure, two-sided candidate/interviewer workflows, and prompt templates.
