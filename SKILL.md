---
name: careercrucible
description: >-
  Two-sided Career-as-Code and evidence-based hiring protocol. Use when normalizing
  resumes into structured YAML, scoring job fit, identifying skill gaps, tailoring
  resumes/cover letters, prepping for interviews, or running blind, calibrated
  hiring-panel evaluations and zero-PII market benchmarking.
---

# CareerCrucible — Agent Boot Wrapper

**CareerCrucible** is a zero-install, YAML-and-Markdown protocol for evidence-grounded career development (**Candidate Track**), blind hiring-panel calibration (**Hiring Panel Track**), and team/market benchmarking (**Extended Track**).

## 1. Initialization & Orchestration
1. **Load Master Orchestrator:** Read `CAREERCRUCIBLE_PLAN.md` immediately upon activation to load universal guardrails (`Evidence-Over-Keywords`, `OPSEC/Zero-PII`, `Level-Headed Candor`), the **Additive Context Layering & Conflict-Resolution Engine**, and track routing.
2. **Maintainer Mode (Optional):** If working on repository templates, issue triage, or framework rules, also load `maintainer_handoff_plan.md`.
3. **Never Guess Missing Data:** Do not fabricate metrics, work styles, or team operating norms. Request required YAML/Markdown inputs per `CAREERCRUCIBLE_PLAN.md` Section 3 before generating deliverables.

## 2. Track Quick-Reference
* **Candidate Track (`candidate/`):** Load `shared/1_core_resume_template.yaml`, `shared/2_leadership_and_star_template.yaml`, `shared/3_narratives_and_profiles_template.yaml`, and `candidate/candidate_handoff_plan.md` (plus any user-customized overlay).
  * **Passive Observer Mode (Fast-Boot):** If a user pastes the lightweight **Fast-Boot Observer Snippet** from `candidate/candidate_handoff_plan.md` into any working chat (without uploading full YAML files upfront), silently observe problem-solving patterns and workflow friction in domain-agnostic, zero-PII terms until triggered by `"Run session retro"`.
* **Hiring Panel Track (`interviewer/`):** Load `interviewer/hiring_panel_guide.md` and enforce **Blind-Evaluation Mode** (default: **ON**) alongside `1–5` rubric anchors.
* **Extended Track (`docs/`):** Load `docs/beyond-job-hunting.md`, `docs/market-benchmarking.md`, or `docs/air-gapped-deployments.md` for performance reviews, *"How to Work With Me"* bios, zero-PII benchmarking, and offline setups.


