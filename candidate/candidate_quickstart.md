# CareerCrucible — Candidate Quick-Start Guide

Welcome to **CareerCrucible**! Instead of maintaining static Word documents that you painfully rewrite for every job application, **CareerCrucible** normalizes your career or academic history into structured YAML—allowing AI to score your job fit, spot skill gaps, recommend free upskilling resources, tailor `.docx` resumes, and simulate gap-targeted interviews.

---

## 1. What Is in Your Candidate Toolkit?

* **`shared/1_core_resume_template.yaml`** — Contact info, target-role summaries, awards, weighted skills (`1–5`), active upskilling tracker, open-source/project work, experience bullets (`1–5` priority), and education.
* **`shared/2_leadership_and_star_template.yaml`** — Core competencies, leadership/collaboration style, guiding motto, behavioral tag definitions, and STAR interview stories.
* **`shared/3_narratives_and_profiles_template.yaml`** *(Optional)* — First-person *"What I Do"* team bio, *"How to Work With Me"* collaboration manual, and LinkedIn profile copy (see `docs/beyond-job-hunting.md`).
* **`candidate/candidate_handoff_plan.md`** — Your session control plane: active guardrails, module upload matrix, and copy-paste prompts.

---

## 2. How to Get Started in 15 Minutes

### Step 1: Populate File 1 (`1_core_resume_template.yaml`)
Open an AI chat, upload **`shared/1_core_resume_template.yaml`** plus your **current resume** (or rough project/coursework notes), and run:

> *"Using the structure and rules in `1_core_resume_template.yaml`, extract my career history, skills, and achievements into a populated `1_core_resume.yaml` file. Assign priority scores (1–5) to bullets, weight my skills (1–5) following the `evidence_over_keywords_rule`, keep every bullet under 28 words, and export the completed YAML file."*

### Step 2: Populate File 2 & File 3 via Interactive Work-Style Intake
Upload **`shared/2_leadership_and_star_template.yaml`** and **`shared/3_narratives_and_profiles_template.yaml`** alongside your populated File 1, and run the **Interactive Work-Style Discovery Intake** prompt from `candidate/candidate_handoff_plan.md`. Answer 5 quick questions about your communication habits, collaboration style, and real problem-solving examples so the AI populates both files without guessing.

### Step 3: Customize Your Handoff Plan

Save a copy of **`candidate/candidate_handoff_plan.md`** with your own guardrails (`max_pages: 1` or `2`, HR title nuances, and privacy/OPSEC boundaries).

---

## 3. Core Workflows to Try Right Away
Use the full copy-paste prompts inside **`candidate/candidate_handoff_plan.md`**:

1. **Check Your Job Match Rating:** Upload `1_core_resume.yaml` + a job description to see an objective fit score (`0–100%`) before writing a resume.
2. **Find Skill Gaps & Free Courses:** Paste 1–3 target job descriptions with `1_core_resume.yaml` to get a ranked upskilling roadmap with free learning resources—plus an optional, schedule-aware study syllabus tailored to your work or class hours.
3. **Self-Audit Unverified Skills:** Run the **Evidence-Over-Keywords Self-Audit** to catch skills rated `weight >= 3` that lack a backing metric bullet.

4. **Generate a Tailored Resume & Cover Letter:** Upload File 1 + File 2 + `candidate_handoff_plan.md` and ask for tailored `.docx` application files.
5. **Simulate a Role-Specific Interview:** Upload File 1 + File 2 alongside a job description to practice both your strongest STAR stories and tough questions about your skill gaps.

---

## Using CareerCrucible as a College Student or Career Changer

No full-time corporate work history yet? Adapt the schema cleanly using academic and hands-on evidence:

* **Map Projects & Campus Roles to `experience:` and `open_source:`:** Use capstone projects, research labs, hackathons, TA/tutoring roles, campus clubs, or part-time jobs (great for ownership and teamwork STAR stories).
* **Follow the Evidence Rule for Class Skills:** Rate a skill `weight: 4` if you built a multi-week capstone or personal project with it, `weight: 3` if used in coursework/labs, and `weight: 1–2` (omit from resumes) if only covered briefly in lecture.
* **Set `max_pages: 1`:** Update `max_pages: 1` in `$schema_guide` and `candidate_handoff_plan.md`, and place `education:` above projects/experience on your generated resume.
* **See a Full Working Example:** Check out **`examples/student-entry-level/`** for a complete 1-page internship dataset.
