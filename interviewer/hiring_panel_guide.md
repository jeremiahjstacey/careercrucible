# CareerCrucible — Hiring Panel & Interview Calibration Guide

Hiring managers, recruiters, and interview panels can use **CareerCrucible** to turn incoming resumes into consistent, easy-to-compare profiles, rank candidates fairly on real evidence, and generate structured interview guides that separate true practitioners from buzzword-stuffed resumes.

### How This Helps Your Hiring Team
* **Fair Apples-to-Apples Comparisons:** Organizes every candidate's resume into the same clean format so you compare actual results rather than formatting styles.
* **Real Proof Over Buzzwords:** Flags skills that are backed by concrete outcomes separately from skills just listed in a header.
* **Aligned Interview Panels:** Gives every interviewer the same calibrated questions and scoring criteria—covering both technical ability and day-to-day team fit.

---

## 1. Active Hiring Guardrails

1. **Require Real Proof for Top Skills (Evidence-Over-Keywords Rule):** Only assign top skill ratings (`weight: 4–5`) when a skill is backed by a concrete project, outcome, or metric in the candidate's work history—never from a keyword list alone. Skills without backing evidence are flagged separately as `unverified_claims`.
2. **Default Blind Review (Blind-Evaluation Option):** Strip out candidate names, locations, and graduation years during initial screening and ranking to reduce unconscious bias.
3. **Consistent Scoring Criteria (Rubric Calibration):** Evaluate every candidate against the exact same role requirements and `1–5` scoring anchors.
4. **Challenge Gut Feelings With Evidence (Panel Candor & Anti-Confirmation Bias):** Apply **`Acknowledge → Ground → Calibrate`**—do not validate early panel enthusiasm or gut impressions without proof. Pair candidate strengths with honest onboarding gaps, scope risks, or blind spots.
5. **Define How Your Team Actually Works (Team Operating Profile Grounding):** Anchor behavioral and work-style interview questions (Tier 4) to a concrete **Team Operating Profile** (how your team communicates, handles ambiguity, reviews work, and escalates blockers) instead of vague culture buzzwords.
6. **Be Honest About Team Strengths & Growing Pains (External Employer-Perception Calibration):** When comparing public company reviews or job-posting language against your team's real day-to-day norms, apply **`Acknowledge → Ground → Calibrate`**—never dismiss recurring employee critiques or coach interviewers to spin weaknesses. Distinguish company-wide legacy issues from local team habits (`team_operating_profile.yaml`) and prepare candid, grounded answers for candidate questions.

---

## 2. Hiring Panel Copy-Paste Prompts

*(Tip: Don't worry about YAML syntax—just paste your job description and resumes into any AI chat alongside these prompts and let the AI handle the formatting.)*

### Step 0: Capture How Your Team Works *(Optional 2-Minute Calibration for Culture & Work-Style Fit)*
*(Run once per hiring team or open role to replace vague "culture fit" buzzwords with concrete team norms)*
> *"Run a structured 5-question Team Operating Profile intake to capture how our team actually works before we score candidates or build interview rubrics. Ask me one concise question at a time covering: (1) communication, feedback & meeting cadence, (2) how engineers navigate ambiguous requirements or shifting priorities, (3) cross-team collaboration & technical disagreement norms, (4) autonomy, code-review rigor & escalation expectations, and (5) what 'culture-add' perspective or habit would make our team stronger—then synthesize our answers into a clean `team_operating_profile.yaml` snippet."*

### Step 1: Organize Candidate Resumes Into Consistent Profiles
*(Paste 1 or more candidate resumes alongside the Job Description)*
> *"Normalize each candidate resume below into a standardized CareerCrucible YAML profile (`candidate_id`, `skills` with `weight: 1–5` and `last_used`, `verified_metrics`, and `unverified_claims`). Enforce the **Evidence-Over-Keywords Rule**: only assign `weight >= 4` when backed by concrete experience or project bullets. Omit candidate names, locations, and graduation years for blind review: [paste job description + candidate resumes]"*

### Step 2: Score & Rank Candidates Against the Role (Technical + Work-Style Fit)
*(Use the candidate profiles from Step 1 + optional `team_operating_profile.yaml`)*
> *"Compare these normalized candidate YAML profiles against the job description and `team_operating_profile.yaml` (if attached). Output a dual-axis comparison matrix scoring each candidate (`0–100%`) separately on: (1) **Technical & Domain Fit (`0–100%`)**—weighted by `verified_metrics` (`weight: 4–5`), recency, and depth of proof—and (2) **Work-Style & Culture-Add Alignment (`0–100%`)**—grounded strictly in observable evidence of communication, collaboration, and ownership norms rather than gut feel—alongside (3) **Key Knowledge Gaps, `unverified_claims`, or Tier 4 Behavioral Probes Needed**."*

### Step 3: Generate a Calibrated Interviewer Guide & Scoring Rubric
*(Run per shortlisted candidate before the interview)*
> *"Using `[candidate_id]`'s normalized YAML profile (`verified_metrics` vs. `unverified_claims`), the target job description, and our `team_operating_profile.yaml` (if attached), generate a 45-minute structured interviewer guide enforcing the **Evidence-Over-Keywords Rule**:
> 1. **Tier 1 — Depth & Ownership Probes (2–3 questions):** Target their strongest `verified_metrics` (`weight: 4–5`) to verify hands-on architectural ownership vs. passive participation.
> 2. **Tier 2 — Unverified Keyword Diagnostics (2–3 questions):** Specifically target skills listed on their resume that lack backing experience bullets (`unverified_claims`). Design scenario-based questions anchored to industry standards and real-world failure modes to test true working proficiency.
> 3. **Tier 3 — Role-Standard & Gap Scenarios (2 questions):** Target missing core requirements from the job description to evaluate how they apply industry best practices in unfamiliar territory.
> 4. **Tier 4 — Work-Style & Culture-Add Diagnostics (1–2 questions, when `team_operating_profile.yaml` is provided):** Target specific team operating norms (e.g., ambiguity handling, feedback cadence, or cross-team friction) using behavioral scenarios grounded in concrete team realities rather than generic culture buzzwords.
> 5. **Calibrated Scoring Anchors (`1–5`):** For every question above, include explicit **'Strong Practitioner Signal'**, **'Surface/Keyword-Only Signal'**, and **'Red Flag'** criteria so all panelists score consistently."*

### Step 4: Audit External Employer Reputation vs. Local Team Reality *(Optional Pre-Loop Calibration)*
*(Run when kicking off a new search or preparing interviewers for senior candidate Q&A)*
> *"Audit how external candidates perceive **[Company / Organization Name]** (via public employee review themes, engineering reputation, and the job description below—or from pasted review excerpts/JD text if offline) against our local `team_operating_profile.yaml` (if attached). Following Guardrail #6 (`Acknowledge → Ground → Calibrate`), output:
> 1. **External Perception Themes:** Top recurring strengths and recurring criticisms candidates encounter online (separating company-wide/legacy patterns from team-level signals).
> 2. **Local Team Reality Delta:** Where our day-to-day team norms align with external reviews—and where our local practices genuinely differ (backed by concrete operating examples rather than spin).
> 3. **Candidate Due-Diligence Prep:** The 3 sharpest culture or friction questions strong candidates will likely ask during reverse-interviews, paired with candid, non-defensive panel talking points and any JD wording fixes needed to prevent expectation mismatches: [paste job description + optional pasted review themes]"*
