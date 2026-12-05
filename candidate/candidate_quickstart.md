# CareerCrucible — Candidate Quick-Start Guide

Welcome to **CareerCrucible**! **Score how well you fit a target job, spot skill gaps, discover free learning resources, tailor `.docx` resumes, and practice tough interview questions**—by organizing your real work or school history once into simple, reusable plain-text templates (YAML) instead of painfully rewriting static Word documents for every application.

---

## 1. What Is in Your Candidate Toolkit?

Don't worry if you've never used YAML before—these are just plain-text files with simple labels that any AI assistant (ChatGPT, Claude, Gemini, or local models) can read and fill out for you:

* **`shared/1_core_resume_template.yaml`** — Your master career file: contact info, target-role summaries, awards, skills rated by how often you use them (`1–5`), active learning goals, projects, work experience, and education.
* **`shared/2_leadership_and_star_template.yaml`** — Your collaboration & interview file: core strengths, how you lead and communicate, your personal problem-solving motto, and real STAR (*Situation, Task, Action, Result*) interview stories.
* **`shared/3_narratives_and_profiles_template.yaml`** *(Optional)* — Your bio & profile file: a first-person *"What I Do"* team intro, a *"How to Work With Me"* guide for teammates, and LinkedIn profile copy (see `docs/beyond-job-hunting.md`).
* **`candidate/candidate_handoff_plan.md`** — Your session cheat sheet: personal preferences (like 1-page vs. 2-page resumes), privacy boundaries, and ready-to-paste AI prompts.

---

## 2. How to Get Started in 15 Minutes

### Step 1: Turn Your Current Resume Into a Reusable Profile (`1_core_resume.yaml`)
You don't need to format anything by hand. Open an AI chat, upload **`shared/1_core_resume_template.yaml`** plus your **current resume** (or rough project/coursework notes), and paste this prompt:

> *"Using the structure and rules in `1_core_resume_template.yaml`, extract my career history, skills, and achievements into a populated `1_core_resume.yaml` file. Assign priority scores (1–5) to bullets, weight my skills (1–5) following the `evidence_over_keywords_rule`, keep every bullet under 28 words, and export the completed YAML file."*

### Step 2: Capture Your Work Style & Interview Stories (Files 2 & 3)
Upload **`shared/2_leadership_and_star_template.yaml`** and **`shared/3_narratives_and_profiles_template.yaml`** alongside your completed File 1, and paste the **Interactive Work-Style Discovery Intake** prompt from `candidate/candidate_handoff_plan.md`. The AI will ask you 5 quick questions about how you communicate, collaborate, and solve problems so it can build both files from your real habits without guessing.

### Step 3: Set Your Personal Preferences (`candidate_handoff_plan.md`)
Save a copy of **`candidate/candidate_handoff_plan.md`** and adjust your personal rules—such as whether you want a `1`-page or `2`-page resume, how your job titles should be framed, and what confidential details should never appear in generated files.

---

## 3. Core Workflows to Try Right Away

Once your profile is ready, use the full copy-paste prompts inside **`candidate/candidate_handoff_plan.md`**:

1. **Check Your Job Match Rating:** Upload `1_core_resume.yaml` + a job description to see an honest fit score (`0–100%`) across both technical skills and work style before writing a resume.
2. **Find Skill Gaps & Free Courses:** Paste 1–3 target job descriptions with `1_core_resume.yaml` to get a ranked learning roadmap with free resources—plus an optional, schedule-aware study plan tailored to your work or class hours.
3. **Catch Unbacked Buzzwords:** Run the **Evidence-Over-Keywords Self-Audit** to spot any skill on your list that lacks a real project or metric to back it up.
4. **Generate a Tailored Resume & Cover Letter:** Upload File 1 + File 2 + `candidate_handoff_plan.md` and ask for tailored `.docx` application files.
5. **Practice a Role-Specific Interview:** Upload File 1 + File 2 alongside a job description to rehearse both your strongest STAR stories and tough questions about your skill gaps.
6. **Capture Real Work Habits Live (Passive Observer Mode):** Paste the 10-second **Fast-Boot Observer Snippet** from `candidate/candidate_handoff_plan.md` at the start of any everyday coding, writing, or planning chat—then say `"Run session retro"` at the end to extract real strengths and workflow lessons into your YAML profile.


---

## Using CareerCrucible as a College Student or Career Changer

No full-time corporate work history yet? You can map academic and hands-on projects into the exact same templates:

* **Use Projects & Campus Roles as Experience:** Map capstone projects, research labs, hackathons, TA/tutoring roles, campus clubs, or part-time jobs into `experience:` and `open_source:` (these make great ownership and teamwork STAR stories).
* **Follow the Evidence Rule for Class Skills:** Rate a skill `weight: 4` if you built a multi-week capstone or personal project with it, `weight: 3` if you used it in coursework or labs, and `weight: 1–2` (omitted from resumes) if it was only mentioned briefly in a lecture.
* **Keep It to 1 Page:** Set `max_pages: 1` in `1_core_resume.yaml` and `candidate_handoff_plan.md`, and place `education:` above projects/experience on your generated resume.
* **See a Full Working Example:** Check out **`examples/student-entry-level/`** for a complete 1-page internship profile.
