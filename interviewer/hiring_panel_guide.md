# SkillSpec — Hiring Panel & Interview Calibration Guide

Hiring managers, tech leads, and interview panels can use **SkillSpec** in reverse—normalizing incoming candidate resumes into structured YAML, ranking candidates consistently against a role description, and generating evidence-based interview guides that separate true practitioners from keyword-stuffed resumes.

---

## 1. Active Hiring Guardrails

1. **Evidence-Over-Keywords Rule:** Only assign `weight: 4–5` to a candidate's skill if it is backed by an explicit accomplishment, project, or metric in their work/open-source history—not just a keyword header. Classify unsupported skills as `unverified_claims`.
2. **Blind-Evaluation Option:** Omit candidate names, addresses, and graduation years during normalization and ranking to reduce unconscious bias.
3. **Consistent Rubric Calibration:** Evaluate every candidate against the same role criteria and `1–5` scoring anchors so panelists compare apples to apples.
4. **Panel Candor & Anti-Confirmation Bias (`Acknowledge → Ground → Calibrate`):** Do not validate a hiring panel's early enthusiasm or gut-feel impressions without evidence. Separate verified candidate accomplishments from unverified claims, and highlight potential role-fit risks, onboarding gaps, or rubric blind spots alongside candidate strengths.


---

## 2. Hiring Panel Copy-Paste Prompts

### Step 1: Normalize Candidate Resumes into SkillSpec YAML
*(Paste 1 or more candidate resumes alongside the Role Description)*
> *"Normalize each candidate resume below into a standardized SkillSpec YAML profile (`candidate_id`, `skills` with `weight: 1–5` and `last_used`, `verified_metrics`, and `unverified_claims`). Enforce the **Evidence-Over-Keywords Rule**: only assign `weight >= 4` when backed by concrete experience or project bullets. Omit candidate names, locations, and graduation years for blind review: [paste job description + candidate resumes]"*

### Step 2: Score & Rank Candidates Against the Role Spec
*(Use the normalized candidate YAML profiles from Step 1)*
> *"Compare these normalized candidate YAML profiles against the job description. Output a comparison matrix scoring each candidate (`0–100%`) across: (1) Core Must-Have Skills (`verified_metrics`), (2) Recency & Depth of Hands-On Proof, and (3) Key Knowledge Gaps or `unverified_claims`."*

### Step 3: Generate an Evidence-Validated Interviewer Guide & Rubric
*(Run per shortlisted candidate before the interview)*
> *"Using `[candidate_id]`'s normalized YAML profile (`verified_metrics` vs. `unverified_claims`) and the target job description, generate a 45-minute structured interviewer guide enforcing the **Evidence-Over-Keywords Rule**:
> 1. **Tier 1 — Depth & Ownership Probes (2–3 questions):** Target their strongest `verified_metrics` (`weight: 4–5`) to verify hands-on architectural ownership vs. passive participation.
> 2. **Tier 2 — Unverified Keyword Diagnostics (2–3 questions):** Specifically target skills listed on their resume that lack backing experience bullets (`unverified_claims`). Design scenario-based questions anchored to industry standards and real-world failure modes to test true working proficiency.
> 3. **Tier 3 — Role-Standard & Gap Scenarios (2 questions):** Target missing core requirements from the job description to evaluate how they apply industry best practices in unfamiliar territory.
> 4. **Calibrated Scoring Anchors (`1–5`):** For every question above, include explicit **'Strong Practitioner Signal'**, **'Surface/Keyword-Only Signal'**, and **'Red Flag'** criteria so all panelists score consistently."*
