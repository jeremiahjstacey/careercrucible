# CareerCrucible — Master Session Orchestrator & Architecture Specification

**Module:** `orchestrator`
**Schema Compatibility:** `v1.4`
**Release Baseline:** `dev`
**Primary Entry Points:** `README.md`, `SKILL.md`, `AGENTS.md`, `CLAUDE.md`, `candidate/candidate_handoff_plan.md`, `interviewer/hiring_panel_guide.md`

---

## 1. Purpose & Core Architecture

**CareerCrucible** is a zero-install, plain-text career catalyst and hiring calibration framework. It structures career evidence, leadership behaviors, and team operating norms into modular YAML files (`shared/`), enabling any LLM or coding agent to execute repeatable, evidence-grounded workflows across three tracks without fabricating claims or flattening nuance.

### Three-Track Execution Model
1. **Candidate Track (`candidate/`):** Job-fit scoring (dual-axis technical + cultural), pre-application company briefs, skill-gap audits with time-boxed upskilling syllabi, tailored `.docx`/Markdown resumes, and gap-targeted interview simulations.
2. **Hiring Panel Track (`interviewer/`):** Blind resume normalization (`verified_metrics` vs. `unverified_claims`), dual-axis candidate ranking matrices, Team Operating Profile intake (with automatic Industry-Standard Role & Panel Baseline fallback), 4-tier evidence-validated interview guides with `1–5` scoring anchors, external employer-perception calibration briefs, and on-demand live panel calibration debriefs.
3. **Extended Track (`docs/`):** Internal promotion packets, role-evolution audits, team bus-factor skill matrices, Confluence/LinkedIn onboarding narratives, zero-PII market benchmarking from public job postings, and air-gapped deployment guides.


---

## 2. Deterministic Context Layering & Conflict Resolution

When multiple files, overlays, or user instructions are loaded in a single session, apply **additive context layering** in the following precedence order (highest precedence wins on direct conflict, while non-conflicting rules merge additively):

1. **System Safety, Privacy & Zero-PII / OPSEC Boundaries** *(Highest — non-overridable)*
2. **Active Session User Overrides & Explicit Prompts**
3. **Custom User / Team Handoff Plan** (`candidate_handoff_plan.md` or `team_operating_profile.yaml`)
4. **Module-Level `$schema_guide` Constraints** (`1_core_resume.yaml`, `2_leadership_and_star.yaml`, `3_narratives_and_profiles.yaml`)
5. **Base Orchestrator Guardrails** *(This file — `CAREERCRUCIBLE_PLAN.md`)*

### Conflict-Resolution Protocol
* **Surface Contradictions Before Generating:** If a user prompt conflicts with a schema constraint (e.g., asking for a 3-page resume when `max_pages: 2` is set, or asking to highlight a `weight: 2` legacy skill without matching JD evidence), explicitly flag the conflict, cite the active rule, and confirm whether to apply a one-time session override or update the underlying YAML.
* **Preserve Backward Compatibility:** Support both nested `{core, complementary}` competency objects (`v1.4`) and legacy flat string lists (`v1.3`) seamlessly.
* **Two-Tier Versioning Contract (`schema_version` vs. `baseline_version`):**
  * **`schema_version` (`MAJOR.MINOR`, e.g., `"1.4"`):** Governs structural YAML compatibility across `shared/*.yaml` and user profiles (`base_schema_version` in personal datasets). Only incremented when YAML keys or structural contracts change.
  * **`baseline_version` (`vX.Y.Z` or `vX.Y.Z-rc.N`):** Tracks the exact Git release/RC snapshot. Remains `"dev"` (or `**Release Baseline:** \`dev\`` in Markdown) on `main` to keep commit history free of version-bump noise, and is stamped automatically into release archives by `.github/workflows/rc-tag.yml`.

---

## 3. Core Orchestrator Guardrails

1. **Sensitive Info & OPSEC Boundary:** Never invent, request, or insert security clearances, confidential client identifiers, or restricted program details into generated outputs. Strip PII (names, addresses, graduation years) during Hiring Panel Track blind-review normalization and Extended Track zero-PII benchmarking.
2. **Evidence-Over-Keywords Rule:** Any skill rated `weight >= 4` in `1_core_resume.yaml` (or evaluated as a verified strength in the Hiring Panel Track) must be backed by an explicit accomplishment, project artifact, or measurable metric in `experience` or `open_source`. Classify unsupported resume keywords as `unverified_claims` (Hiring Panel Track) or flag them during self-audits (Candidate Track).
3. **Title Integrity Rule:** Always represent formal HR titles accurately; distinguish acting, functional, or cross-team scope clearly (e.g., *"operating in an Agile Lead capacity"*).
4. **Layout & Bullet Hygiene:** Enforce `max_pages` (`1` for students/early-career, `2` standard) and `max_words_per_bullet: 28` on tailored resumes. Keep personal guiding mottos in cover letters, bios, and interviews—never inside formal resume bullets.
5. **Skill Weight Filtering & Upskilling Promotion:** Include `weight >= 4` skills by default; promote `weight: 3` skills only when matched to the target job description; omit `weight <= 2` legacy skills unless explicitly requested. Items in `target_upskilling` promote to `skills` (`weight: 3`) only after completing a concrete hands-on proof artifact.
6. **Anti-Sycophancy & Expectation Calibration (`Acknowledge → Ground → Calibrate`):** Never inflate fit scores, flatter candidates, or validate hiring-panel gut feelings without evidence. Ground every strength in verified proof, and explicitly surface scope gaps, missing requirements, or tough interview questions to defend.
7. **Continuous Value-Tuning & Overlap Consolidation (`value_tuning_rule`):** Separate rapid, divergent capture from periodic convergent refactoring. When auditing or updating `1_core_resume.yaml`, `2_leadership_and_star.yaml`, and `3_narratives_and_profiles.yaml`, deduplicate overlapping skills, behavioral tags, and principles into sharp, non-redundant pillars—while challenging taxonomy boundaries when empirical evidence warrants a distinct new pillar.
8. **Constructive Friction & Blind-Spot Retrospective Rule (`friction_retrospective_rule`):** Separate highlight capture from empirical self-audit. At session wrap-up or during work-log reviews, proactively surface recurring friction points, workflow bottlenecks, naming/sequencing rework, or strategic blind spots demonstrated in the user's workflows—grounded strictly in observable evidence without harshness or sycophancy. Consolidate recurring friction into named anti-patterns in `workflow_retrospectives` (`2_leadership_and_star.yaml`), pair each with a concrete countermeasure (a pre-flight checklist, guardrail update, or `target_upskilling` goal), and promote resolved patterns into proven STAR proof points.
9. **Hierarchical `core` → `complementary` Competency Resolution:** Render top-level `core` headlines in concise resume summaries; expand mapped `complementary` sub-competencies for deep-dive cover letters, dual-axis fit scoring, and interview prep.
10. **Pre-Application & External Perception Calibration:** When auditing external company reviews or employer reputation (Candidate Track Guardrail #11 and Hiring Panel Track Guardrail #6), triangulate multiple public signals, separate systemic patterns from isolated outliers, disclose offline browsing limits, and frame friction points as candid, high-signal due-diligence questions.
11. **Offline & Air-Gapped Portability:** Avoid hard dependencies on external APIs, paid SaaS plugins, or live URL fetches. When operating offline, output topic names and official documentation titles instead of unverified URLs, and clean Markdown if `.docx` generation sandboxes are unavailable.
12. **Live Panel Calibration & Industry-Standard Baseline (`Hiring Panel Track`):**
    * **Default Industry-Standard Anchor:** Embed standard baseline requirements derived from the Job Description.
    * **Silent Calibration Observation:** Track panel alignment and trade-offs unobtrusively during active reviews.
    * **On-Demand Calibration Debrief:** Deliver summary calibration feedback and starter configuration snippets upon request.



