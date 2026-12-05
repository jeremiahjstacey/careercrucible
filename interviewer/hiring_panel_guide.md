# CareerCrucible — Hiring Panel & Interview Calibration Guide
**Release Baseline:** `dev`

**Rank applicants fairly on proven results, catch resume buzzwords early, and run consistent interviews anchored to how your team actually works**—by organizing incoming resumes into simple, side-by-side profiles that any AI assistant can score and audit.

### How This Helps Your Hiring Team
* **Fair, Apples-to-Apples Comparisons:** Turns every incoming resume into the exact same structured scorecard so candidates are judged on verified impact rather than resume formatting.
* **Spot Real Experience vs. Buzzwords:** Separates proven accomplishments (`weight: 4–5`) from unverified skill claims so interviewers know exactly what to probe.
* **Consistent Questions Across Every Panelist:** Gives your team a calibrated interview guide with clear `1–5` scoring criteria tailored to each candidate's strengths, gaps, and your team's real working norms.

---

## 1. Active Hiring Guardrails

1. **Require Real Proof for Top Skills (Evidence-Over-Keywords):** Only rate a candidate's skill `weight: 4–5` if it is backed by an explicit accomplishment, project, or metric in their work/open-source history—not just a keyword header. Flag unsupported skills as `unverified_claims`.
2. **Default Blind Review (Reduce Bias):** Strip candidate names, addresses, and graduation years during initial screening and ranking to reduce unconscious bias.
3. **Consistent Rubric Calibration:** Evaluate every candidate against the exact same role criteria and `1–5` scoring anchors.
4. **Challenge Gut Feelings With Evidence (`Acknowledge → Ground → Calibrate`):** Do not validate a hiring panel's early enthusiasm or gut-feel impressions without evidence. Separate verified candidate accomplishments from unverified claims, and highlight potential role-fit risks, onboarding gaps, or rubric blind spots alongside candidate strengths.
5. **Anchor Culture Questions to Real Team Norms (With Industry-Standard Fallback):** Link Tier 4 behavioral questions to your `team_operating_profile.yaml` or allow the AI to synthesize an **Industry-Standard Role & Panel Baseline** directly from the Job Description if no profile exists yet.
6. **Be Honest About Team Strengths & Growing Pains (External Employer-Perception Calibration):** When auditing external employer perception (public employee reviews, engineering reputation, or job-posting framing) against local team reality, apply **`Acknowledge → Ground → Calibrate`**—never dismiss recurring external critiques as mere noise, and never coach panelists to spin weaknesses. Distinguish enterprise-wide legacy issues from local team operating norms (`team_operating_profile.yaml`) and equip interviewers with candid, evidence-backed answers for sharp candidate due-diligence questions.
7. **Calibrate Your Panel Against Industry Norms:** Let the AI quietly track panel weighting differences relative to standard industry baselines and run **Step 5** at a natural pause to highlight team priorities and draft a reusable `team_operating_profile.yaml`.


---

## 2. Hiring Panel Copy-Paste Prompts

### Step 0: Capture Your Team Operating Profile *(2-Minute Calibration for Culture-Add Questions)*
*(Run once per hiring team or job opening so interview questions reflect how your team actually works—preventing awkward work-style mismatches later)*
> *"Run a structured 5-question Team Operating Profile intake to capture how our team actually works before we score candidates or build interview rubrics. Ask me one concise question at a time covering: (1) communication, feedback & meeting cadence, (2) how engineers navigate ambiguous requirements or shifting priorities, (3) cross-team collaboration & technical disagreement norms, (4) autonomy, code-review rigor & escalation expectations, and (5) what 'culture-add' perspective or habit would make our team stronger—then synthesize our answers into a clean `team_operating_profile.yaml` snippet."*

### Step 1: Turn Candidate Resumes into Side-by-Side Profiles
*(Paste 1 or more candidate resumes alongside the Job Description)*
> *"Normalize each candidate resume below into a standardized CareerCrucible YAML profile (`candidate_id`, `skills` with `weight: 1–5` and `last_used`, `verified_metrics`, and `unverified_claims`). Enforce the **Evidence-Over-Keywords Rule**: only assign `weight >= 4` when backed by concrete experience or project bullets. Omit candidate names, locations, and graduation years for blind review: [paste job description + candidate resumes]"*

### Step 2: Score & Rank Candidates Against the Role
*(Use the candidate profiles from Step 1 + optional `team_operating_profile.yaml`)*
> *"Compare these normalized candidate YAML profiles against the job description and `team_operating_profile.yaml` (if attached). Output a dual-axis comparison matrix scoring each candidate (`0–100%`) separately on: (1) **Technical & Domain Fit (`0–100%`)**—weighted by `verified_metrics` (`weight: 4–5`), recency, and depth of proof—and (2) **Work-Style & Culture-Add Alignment (`0–100%`)**—grounded strictly in observable evidence of communication, collaboration, and ownership norms rather than gut feel—alongside (3) **Key Knowledge Gaps, `unverified_claims`, or Tier 4 Behavioral Probes Needed**."*

### Step 3: Generate a Calibrated Interviewer Guide & Scorecard
*(Run per shortlisted candidate before the interview)*
> *"Using `[candidate_id]`'s normalized YAML profile (`verified_metrics` vs. `unverified_claims`), the target job description, and our `team_operating_profile.yaml` (if attached), generate a 45-minute structured interviewer guide enforcing the **Evidence-Over-Keywords Rule**:
> 1. **Tier 1 — Depth & Ownership Probes (2–3 questions):** Target their strongest `verified_metrics` (`weight: 4–5`) to verify hands-on architectural ownership vs. passive participation.
> 2. **Tier 2 — Unverified Keyword Diagnostics (2–3 questions):** Specifically target skills listed on their resume that lack backing experience bullets (`unverified_claims`). Design scenario-based questions anchored to industry standards and real-world failure modes to test true working proficiency.
> 3. **Tier 3 — Role-Standard & Gap Scenarios (2 questions):** Target missing core requirements from the job description to evaluate how they apply industry best practices in unfamiliar territory.
> 4. **Tier 4 — Work-Style & Culture-Add Diagnostics (1–2 questions, when `team_operating_profile.yaml` is provided):** Target specific team operating norms (e.g., ambiguity handling, feedback cadence, or cross-team friction) using behavioral scenarios grounded in concrete team realities rather than generic culture buzzwords.
> 5. **Calibrated Scoring Anchors (`1–5`):** For every question above, include explicit **'Strong Practitioner Signal'**, **'Surface/Keyword-Only Signal'**, and **'Red Flag'** criteria so all panelists score consistently."*

### Step 4: External Employer-Perception vs. Team-Reality Calibration Brief *(Optional Pre-Loop Calibration)*
*(Run when kicking off a job opening or preparing panelists for senior candidate Q&A)*
> *"Audit how external candidates perceive **[Company / Organization Name]** (via public employee review themes, engineering reputation, and the job description below—or from pasted review excerpts/JD text if offline) against our local `team_operating_profile.yaml` (if attached). Following Guardrail #6 (`Acknowledge → Ground → Calibrate`), output:
> 1. **External Perception Themes:** Top recurring strengths and recurring criticisms candidates encounter online (separating company-wide/legacy patterns from team-level signals).
> 2. **Local Team Reality Delta:** Where our day-to-day team norms align with external reviews—and where our local practices genuinely differ (backed by concrete operating examples rather than spin).
> 3. **Candidate Due-Diligence Prep:** The 3 sharpest culture or friction questions strong candidates will likely ask during reverse-interviews, paired with candid, non-defensive panel talking points and any JD wording fixes needed to prevent expectation mismatches: [paste job description + optional pasted review themes]"*

### Step 5: Live Panel Calibration & Industry-Standard Baseline Debrief *(Optional Session Wrap-Up)*
*(Run at a natural pause or end of a candidate review/interview-prep session—especially helpful if you didn't start with a `team_operating_profile.yaml`)*
> *"Run a plain-English **Panel Calibration & Baseline Debrief** on our session so far. Compare how our panel weighed candidate evidence, must-haves vs. coachable gaps, and culture-add expectations against a standard **Industry-Standard Role & Panel Baseline** for this role:
> 1. **Unstated Team Priorities:** Where our panel naturally leaned harder or lighter than typical industry hiring norms—and why that matters.
> 2. **Rubric & Question Blind Spots:** Any criteria we left vague, over-indexed on (such as tool syntax over proven outcomes), or should sharpen before interviewing more candidates.
> 3. **Ready-to-Save Team Operating Profile Draft:** Synthesize our real priorities from this session into a clean `team_operating_profile.yaml` snippet we can save and reuse for future candidates."*
