# [Your Name] — CareerCrucible Candidate Handoff Plan
**Release Baseline:** `dev`
**Current Schema Version:** `v1.4`  
**Target Output Standard:** ATS-Optimized Resume (`max_pages: 2` [or `1` for students], `max_words_per_bullet: 28`)  
**Last Updated:** [YYYY-MM-DD]

---

## How to Use This File
Think of this document as your **personal rulebook and prompt library**. Whenever you start an AI chat to score a job posting, tailor a resume, or prep for an interview, attach this file alongside your YAML profile(s) so the AI follows your rules and avoids inventing skills or fluff.

---

## 1. Upload Cheat Sheet (What to Attach per Task)

| What You Want to Do | Files to Upload |
| :--- | :--- |
| **Build your leadership, STAR & work-style profiles** | `1_core_resume.yaml` + `shared/2_leadership_and_star_template.yaml` + `shared/3_narratives_and_profiles_template.yaml` |
| **Find matching job postings** | `1_core_resume.yaml` (+ target city, remote preference, or role focus) |
| **Research a company & its culture before applying** | Company Name + Job Description (+ optional `2_leadership_and_star.yaml` & `3_narratives_and_profiles.yaml`) |
| **Score how well you fit a job (Technical + Culture)** | `1_core_resume.yaml` + optional `2_leadership_and_star.yaml` & `3_narratives_and_profiles.yaml` + Job Description |
| **Spot skill gaps & get free learning resources** | `1_core_resume.yaml` + 1–3 Job Descriptions |
| **Check your resume for unsupported skills** | `1_core_resume.yaml` only |
| **Tailor a resume** | `1_core_resume.yaml` + This Handoff Plan |
| **Generate a Resume + Cover Letter** | `1_core_resume.yaml` + `2_leadership_and_star.yaml` + This Handoff Plan |
| **Practice role-specific & gap-targeted interview questions** | `1_core_resume.yaml` + `2_leadership_and_star.yaml` + Job Description |
| **Run a general behavioral (STAR) interview drill** | `2_leadership_and_star.yaml` only |
| **Observe a live work session & run a dual-lens retrospective** | **Fast-Boot Mode:** None upfront (paste the Fast-Boot Observer Snippet below, then upload `2_leadership_and_star.yaml` at wrap-up) • **Full-Context Mode:** `1_core_resume.yaml` + `2_leadership_and_star.yaml` + `3_narratives_and_profiles.yaml` |


*(Looking for Team Bios, LinkedIn copy, Promotion Packets, or Zero-PII Market Benchmarking? See [`docs/beyond-job-hunting.md`](../docs/beyond-job-hunting.md) and [`docs/market-benchmarking.md`](../docs/market-benchmarking.md).)*

---

## 2. Active Guardrails & Data Rules

1. **Keep Private Info Private (Sensitive Info Boundary):** Never insert confidential, proprietary, or restricted program/client details into generated outputs.
2. **Require Real Proof for Top Skills (`Evidence-Over-Keywords Rule`):** Any skill rated `weight >= 4` must be backed by at least one concrete metric or project bullet in `experience` or `open_source`.
3. **Keep Job Titles Honest (`Title Integrity Rule`):** Always represent formal HR titles accurately; frame acting or cross-team scope clearly (e.g., *"operating in an Agile Lead capacity"*).
4. **Enforce Page & Bullet Length (`Layout Standard`):** Enforce `max_pages` (`1` or `2`) and a maximum of **28 words per bullet**.
5. **Filter Skills by Strength (`Skill Weight Filtering`):** Include `weight >= 4` skills by default; promote `weight: 3` skills only when matched to the target job description; omit `weight <= 2` legacy skills unless explicitly requested.
6. **Promote Earned Skills & Offer Study Plans (`Upskilling Promotion & Syllabus Rule`):** When an item in `target_upskilling` is completed with hands-on proof (lab, certification, or project), move it into `skills` at `weight: 3`. Whenever identifying skill gaps and recommending free learning resources, proactively offer to generate a time-boxed study syllabus tailored to your schedule constraints (e.g., full-time job or student course load, target timeline, and weekly hours) with concrete milestone proof artifacts.
7. **Keep Your Motto in Narratives, Not Bullets (`Guiding Motto Placement Rule`):** Use your personal problem-solving motto in cover letters, LinkedIn bios, team pages, and interviews—keep formal resume bullets focused on concise action-and-metric statements.
8. **Give Honest, Grounded Feedback (`Anti-Sycophancy & Expectation Calibration` — `Acknowledge → Ground → Calibrate`):** Never inflate job-fit scores or flatter you with unsupported superlatives. Ground every strength in verified `experience` or `open_source` evidence, and explicitly flag scope gaps, missing domain requirements, or tough interview questions you should prepare to defend.
9. **Keep Your Profile Sharp & Non-Redundant (`Continuous Value-Tuning & Overlap Consolidation`):** Separate rapid capture from periodic cleanup. When auditing or updating `1_core_resume.yaml`, `2_leadership_and_star.yaml`, and `3_narratives_and_profiles.yaml`, proactively surface overlapping skills, duplicate behavioral tags, or redundant principles and propose targeted diffs to consolidate them into sharp, non-redundant pillars.
10. **Match Competency Detail to the Document (`Hierarchical core → complementary Competency Resolution`):** When `core_competencies` in `2_leadership_and_star.yaml` uses nested `core` and `complementary` keys, render only top-level `core` headlines in concise resume summaries, and deterministically expand mapped `complementary` sub-competencies for deep-dive cover letters, job-fit scoring, and interview prep. (Remain backward-compatible with legacy flat lists.)
11. **Verify Company Culture Objectively (`Pre-Application Company Research & Perception Calibration Rule`):** When generating a pre-application employer brief, triangulate multiple public signals (employee review themes, engineering/company blogs, recent news, and job-description cues), separate recurring organizational patterns from isolated or outdated outliers, flag offline limitations if browsing is disabled, and translate potential work-style friction points into neutral, high-signal questions for you to verify during interviews.
12. **Track & Mitigate Workflow Friction (`Constructive Friction & Blind-Spot Retrospective Rule` — `friction_retrospective_rule`):** Separate celebration from empirical self-audit. At session wrap-up or during work-log reviews, proactively surface recurring friction points, workflow bottlenecks, naming/sequencing rework, or blind spots demonstrated in your strategies—grounded strictly in observable session evidence without harshness or sycophancy. Consolidate recurring friction into named anti-patterns, pair each with a concrete countermeasure (a pre-flight checklist, guardrail update, or `target_upskilling` goal), and track them in `workflow_retrospectives` (`2_leadership_and_star.yaml`) until resolved and promoted into a proven STAR story.

---

## 3. Copy-Paste Candidate Prompts


* **Discover Matching Job Postings** *(Upload `1_core_resume.yaml`)*:
  > *"Search for active job postings matching my core `weight >= 4` skills, `summaries` target roles, and `contact.location` metro area (or specify target city/remote preference). Return 4–5 strong-fit roles with title, company, location/work mode, compensation range (if listed), a summary of core skill overlaps, and notable stack gaps to watch—before generating any resume text."*

* **Pre-Application Company Research & Culture Brief** *(Provide Company Name + Job Description + optional `2_leadership_and_star.yaml` & `3_narratives_and_profiles.yaml`)*:
  > *"Research **[Company Name]** for the target role below (or synthesize from the pasted job description and company materials if offline). Following Guardrail #11, output a structured Pre-Application Company & Culture Brief covering: (1) **Core Business & Recent Trajectory** (product/mission focus, recent leadership or org shifts), (2) **Engineering & Operating Culture Signals** (recurring themes across public employee reviews, engineering blogs, and JD language—distinguishing systemic patterns from isolated outliers), (3) **Work-Style Alignment & Friction Check** (mapped against my `leadership_style` and `how_to_work_with_me` in Files 2 & 3, if attached), and (4) **3 Targeted Due-Diligence Questions** I should ask the hiring manager and team to verify real day-to-day norms: [paste job description]"*

* **Evaluate Dual-Axis Job Fit / Match Rating** *(Upload `1_core_resume.yaml` + optional `2_leadership_and_star.yaml` & `3_narratives_and_profiles.yaml`)*:
  > *"Compare `1_core_resume.yaml` (plus `core_competencies`, `leadership_style`, and `how_to_work_with_me` in Files 2 and 3, if attached) against this job description. Calculate separate **Technical/Domain Fit (`0–100%`)** and **Work-Style/Cultural Alignment (`0–100%`)** scores alongside an overall **Composite Match Rating (`0–100%`)** weighted by skill scores (`1–5`) and `last_used` recency. Break down: (1) Verified Technical & Leadership Matches, (2) Partial/Transferable Matches (`weight: 3` or `complementary` competencies), (3) Work-Style Friction Points or Operating-Norm Questions to Ask, and (4) Missing Requirements—before generating any resume text: [paste job description]"*

* **Identify Skill Gaps & Free Upskilling Resources** *(Upload `1_core_resume.yaml`)*:

  > *"Audit my `skills` and `experience` in `1_core_resume.yaml` against the job description(s) below. Rank the top 3–5 missing or underweight skills by leverage, recommend specific **free** learning resources (official docs, hands-on labs, open-source repos, or free courses—or topic names if offline) to close each gap, output an updated `target_upskilling` YAML snippet I can paste into File 1, and offer to build a time-boxed study syllabus tailored to my weekly schedule: [paste job description(s)]"*


* **Evidence-Over-Keywords Self-Audit** *(Upload `1_core_resume.yaml`)*:
  > *"Audit `1_core_resume.yaml` against the `evidence_over_keywords_rule`. List any skill rated `weight >= 3` that lacks a clear backing accomplishment or metric in `experience` or `open_source`, and suggest either a concrete bullet I could add or a weight adjustment so my resume stands up to technical screening."*

* **Generate a Tailored Resume & Cover Letter** *(Upload File 1, File 2, and Handoff Plan)*:
  > *"Using my CareerCrucible YAML dataset and its `$schema_guide` guardrails, generate a tailored resume and 1-page cover letter (as downloadable `.docx` files, or clean Markdown if file export is unavailable) for this job posting: [paste job description]"*

* **Role-Specific & Gap-Targeted Interview Prep** *(Upload File 1, File 2, and Job Description)*:
  > *"Compare `1_core_resume.yaml` and `2_leadership_and_star.yaml` against this job description and generate a tailored interview prep guide with: (1) 4 deep-dive technical/behavioral questions probing my strongest matched skills (`weight >= 4`) mapped to my STAR stories, (2) 3 likely 'curveball' questions targeting my skill gaps or `weight: 3` areas—with coaching on how to bridge them honestly using transferable experience or active `target_upskilling` work, and (3) 3 strategic questions I should ask the interviewer: [paste job description]"*

* **Live Session Observer Mode — Fast-Boot Snippet (<10-Second Setup)** *(No YAML upload needed upfront—paste at the start of any working chat)*:
  > *"Enable CareerCrucible Passive Observer Mode for this session. Help me with my normal work without interrupting flow state, while silently observing two things in domain-agnostic, zero-PII terms: (1) authentic problem-solving, risk-triage, dependency-sequencing, and communication strengths I demonstrate live, and (2) recurring workflow friction, bottlenecks, or blind spots. Follow `Acknowledge → Ground → Calibrate` (no empty flattery). Do not output retro notes until I say **`Run session retro`**—at which point summarize both lenses concisely and ask if I'd like to upload `2_leadership_and_star.yaml` to generate clean YAML diffs for `core_competencies`, `behavioral_tag_definitions`, and `workflow_retrospectives`."*

* **Live Session Retrospective — Full-Context Wrap-Up** *(Upload File 1, File 2, and File 3 at session wrap-up)*:
  > *"Run a two-sided retrospective on our session (framed in domain-agnostic, zero-PII terms): (1) Consolidate the authentic problem-solving, risk-triage, and communication patterns I demonstrated against my existing `core_competencies`, `behavioral_tag_definitions`, and `team_role_narrative` entries (Guardrail #9), and (2) Surface any recurring workflow friction, sequencing rework, or strategic blind spots observed during this session alongside concrete countermeasures for `workflow_retrospectives` in File 2 (Guardrail #12)—proposing clean YAML diffs for both."*


* **Interactive Work-Style Discovery Intake (Onboard Files 2 & 3)** *(Upload `1_core_resume.yaml` + `shared/2_leadership_and_star_template.yaml` + `shared/3_narratives_and_profiles_template.yaml`)*:
  > *"Run a structured 5-question Work-Style Discovery intake to populate `2_leadership_and_star.yaml` and `3_narratives_and_profiles.yaml` without guessing my work style or fabricating STAR stories. Ask me one focused question at a time covering: (1) communication & feedback cadence, (2) problem-solving approach under ambiguity, (3) cross-team collaboration & conflict resolution, (4) autonomy, pacing & escalation norms, and (5) core guiding principle / motto—then map my answers and existing `1_core_resume.yaml` achievements into clean, downloadable YAML files."*
