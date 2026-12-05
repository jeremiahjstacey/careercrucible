# [Your Name] — CareerCrucible Candidate Handoff Plan

**How to Use This File:** Think of this document as your personal instruction manual for the AI. Upload it alongside your career YAML files so the AI follows your formatting preferences, privacy rules, and tone guidelines—and use the copy-paste prompts in Section 3 to run any career workflow in seconds.

**Current Schema Version:** `v1.4`  
**Target Output Standard:** ATS-Optimized Resume (`max_pages: 2` [or `1` for students], `max_words_per_bullet: 28`)  
**Last Updated:** [YYYY-MM-DD]

---

## 1. Quick Upload Cheat Sheet (What to Attach per Task)

| What You Want to Do | Files to Upload |
| :--- | :--- |
| **Set up your work style, stories & team bio** | `1_core_resume.yaml` + `shared/2_leadership_and_star_template.yaml` + `shared/3_narratives_and_profiles_template.yaml` |
| **Find matching job postings** | `1_core_resume.yaml` (+ your target city, remote preference, or role focus) |
| **Research a target company & culture** | Company Name + Job Description (+ optional `2_leadership_and_star.yaml` & `3_narratives_and_profiles.yaml`) |
| **Check how well you fit a job (Skills + Culture)** | `1_core_resume.yaml` + optional `2_leadership_and_star.yaml` & `3_narratives_and_profiles.yaml` + Job Description |
| **Spot skill gaps & find free learning resources** | `1_core_resume.yaml` + 1–3 Job Descriptions |
| **Double-check your resume for unbacked claims** | `1_core_resume.yaml` only |
| **Tailor a resume for a specific job** | `1_core_resume.yaml` + This Handoff Plan |
| **Generate a tailored Resume + Cover Letter** | `1_core_resume.yaml` + `2_leadership_and_star.yaml` + This Handoff Plan |
| **Prep for a specific job interview** | `1_core_resume.yaml` + `2_leadership_and_star.yaml` + Job Description |
| **Practice general behavioral (STAR) stories** | `2_leadership_and_star.yaml` only |

*(Looking for Team Bios, LinkedIn copy, Performance Reviews, or Salary/Market Benchmarking? See [`docs/beyond-job-hunting.md`](../docs/beyond-job-hunting.md) and [`docs/market-benchmarking.md`](../docs/market-benchmarking.md).)*

---

## 2. Your Personal Rules & Guardrails

1. **Keep Private Info Private (Sensitive Info Boundary):** Never include confidential company secrets, proprietary project details, or restricted client information in generated resumes or cover letters.
2. **Real Proof Over Buzzwords (`Evidence-Over-Keywords`):** Any skill rated `weight >= 4` (top proficiency) must be backed by at least one concrete metric, project outcome, or accomplishment in `experience` or `open_source`.
3. **Honest Job Titles (`Title Integrity Rule`):** Always list your official HR job title accurately, and describe acting or cross-team leadership clearly (for example, *"operating in an Agile Lead capacity"*).
4. **Clean, Concise Formatting:** Keep resumes within `max_pages` (`1` or `2` pages) and cap every bullet point at **28 words or fewer**.
5. **Show Your Strongest Skills First:** Include top skills (`weight >= 4`) by default; bring in supporting skills (`weight: 3`) only when they match the job posting; leave out outdated or minor skills (`weight <= 2`) unless asked.
6. **Turn Learning Into Resume Proof (`Upskilling Promotion & Syllabus Rule`):** Once you finish a goal in `target_upskilling` with hands-on proof (a lab, certification, or project), promote it to `skills` at `weight: 3`. Whenever the AI spots a skill gap and shares free resources, ask it to build a step-by-step study schedule tailored to your weekly free hours.
7. **Where to Use Your Personal Motto:** Save your guiding problem-solving motto for cover letters, LinkedIn summaries, team bios, and interviews—keep formal resume bullets strictly focused on actions and measurable results.
8. **Honest Feedback Over Flattery (`Acknowledge → Ground → Calibrate`):** Never inflate job-fit scores or flatter you with empty buzzwords. Ground every strength in real proof from your files, and clearly flag missing requirements or tough interview questions you should prepare to answer.
9. **Keep Your Career Files Clean & Duplicate-Free:** When updating `1_core_resume.yaml`, `2_leadership_and_star.yaml`, and `3_narratives_and_profiles.yaml`, ask the AI to spot overlapping skills, repeated personality tags, or redundant bullet points and suggest clean merges.
10. **Smart Skill Grouping (`core` → `complementary` Resolution):** When your strengths in `2_leadership_and_star.yaml` are grouped into broad headlines (`core`) and detailed sub-skills (`complementary`), use only the broad headlines on short resumes, and expand the detailed sub-skills in cover letters, fit checks, and interview prep.
11. **Balanced Company Research (`Pre-Application Perception Calibration`):** When researching a prospective employer, look across multiple public sources (employee reviews, engineering blogs, news, and job posts), separate recurring patterns from one-off complaints, note if live web search is turned off, and turn potential culture friction points into neutral, smart questions you can ask during your interview.

---

## 3. Copy-Paste Candidate Prompts

* **Discover Matching Job Postings** *(Upload `1_core_resume.yaml`)*:
  > *"Search for active job postings matching my core `weight >= 4` skills, `summaries` target roles, and `contact.address` metro area (or specify target city/remote preference). Return 4–5 strong-fit roles with title, company, location/work mode, compensation range (if listed), a summary of core skill overlaps, and notable stack gaps to watch—before generating any resume text."*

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

* **Live Behavioral Capture & Competency Consolidation** *(Upload File 1, File 2, and File 3 at session wrap-up)*:
  > *"Review the authentic problem-solving, risk-triage, and communication patterns I demonstrated during this session (framed in domain-agnostic, zero-PII terms). Deduplicate them against my existing `core_competencies`, `behavioral_tag_definitions`, and `what_i_bring` entries, and propose clean YAML diffs to consolidate net-new behavioral strengths."*

* **Interactive Work-Style Discovery Intake (Onboard Files 2 & 3)** *(Upload `1_core_resume.yaml` + `shared/2_leadership_and_star_template.yaml` + `shared/3_narratives_and_profiles_template.yaml`)*:
  > *"Run a structured 5-question Work-Style Discovery intake to populate `2_leadership_and_star.yaml` and `3_narratives_and_profiles.yaml` without guessing my work style or fabricating STAR stories. Ask me one focused question at a time covering: (1) communication & feedback cadence, (2) problem-solving approach under ambiguity, (3) cross-team collaboration & conflict resolution, (4) autonomy, pacing & escalation norms, and (5) core guiding principle / motto—then map my answers and existing `1_core_resume.yaml` achievements into clean, downloadable YAML files."*
