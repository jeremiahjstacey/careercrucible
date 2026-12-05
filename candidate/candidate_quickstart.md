# CareerCrucible — Candidate Quick-Start Guide

Welcome to **CareerCrucible**! Instead of maintaining static Word documents that you have to painfully rewrite for every job application, **CareerCrucible** organizes your work or school history into a simple, reusable plain-text profile (saved in YAML format). 

Once your profile is set up, any AI assistant (ChatGPT, Claude, Gemini, or an internal company model) can score how well you fit a job, spot skill gaps, recommend free learning resources, generate tailored `.docx` resumes, and simulate practice interviews—without exaggerating or inventing your experience.

---

## 1. What Is in Your Candidate Toolkit?

Don't worry if you've never worked with YAML files before—they are just structured text files that AI reads reliably. You don't have to write them by hand; the AI will build them from your existing resume.

* **`shared/1_core_resume_template.yaml`** — Your master career record: contact info, target-role summaries, awards, skills rated by real-world usage (`1–5`), an active learning tracker, projects, experience bullets, and education.
* **`shared/2_leadership_and_star_template.yaml`** — Your collaboration style and interview stories: core strengths, how you lead or work with teammates, your personal problem-solving motto, and concrete Situation-Task-Action-Result (STAR) examples.
* **`shared/3_narratives_and_profiles_template.yaml`** *(Optional)* — Ready-to-use copy for internal team bios (*"What I Do"* and *"How to Work With Me"* pages) and your LinkedIn profile (see `docs/beyond-job-hunting.md`).
* **`candidate/candidate_handoff_plan.md`** — Your personal preference sheet and prompt library: tells the AI your formatting rules (like 1-page vs. 2-page limits), privacy boundaries, and gives you copy-paste prompts for every task.

---

## 2. How to Get Started in 15 Minutes

### Step 1: Build Your Master Career File (`1_core_resume.yaml`)
You don't need to format anything manually. Open an AI chat, upload **`shared/1_core_resume_template.yaml`** plus your **current resume** (or rough project/coursework notes), and paste this prompt:

> *"Using the structure and rules in `1_core_resume_template.yaml`, extract my career history, skills, and achievements into a populated `1_core_resume.yaml` file. Assign priority scores (1–5) to bullets, weight my skills (1–5) following the `evidence_over_keywords_rule`, keep every bullet under 28 words, and export the completed YAML file."*

### Step 2: Capture Your Work Style & Interview Stories (Files 2 & 3)
Instead of staring at blank templates, let the AI interview you. Upload **`shared/2_leadership_and_star_template.yaml`** and **`shared/3_narratives_and_profiles_template.yaml`** alongside your completed File 1, and run the **Interactive Work-Style Discovery Intake** prompt from `candidate/candidate_handoff_plan.md`. Answer 5 quick questions about your communication habits, teamwork style, and real problem-solving wins so the AI populates both files accurately without guessing.

### Step 3: Save Your Personal Preferences (`candidate_handoff_plan.md`)
Save a copy of **`candidate/candidate_handoff_plan.md`** and tweak your personal preferences at the top—such as your preferred resume length (`max_pages: 1` or `2`), any exact HR job title nuances, and confidential company details you never want included in generated drafts.

---

## 3. Everyday Workflows to Try Right Away
Once your files are ready, use the full copy-paste prompts inside **`candidate/candidate_handoff_plan.md`** to:

1. **Check Your Job Match Rating:** Upload `1_core_resume.yaml` + a job posting to get an honest, two-way fit score (`0–100%` for technical skills and work style) before spending time writing an application.
2. **Find Skill Gaps & Free Courses:** Paste 1–3 target job descriptions alongside `1_core_resume.yaml` to get a ranked list of missing skills, free learning resources, and an optional week-by-week study schedule tailored to your free hours.
3. **Self-Audit Unverified Skills:** Run the **Evidence-Over-Keywords Self-Audit** to catch any skill rated `weight >= 3` that lacks a real project or metric backing it up—so you never get caught off guard in a technical screen.
4. **Generate a Tailored Resume & Cover Letter:** Upload File 1 + File 2 + `candidate_handoff_plan.md` and ask for tailored `.docx` application files built strictly from your verified facts.
5. **Simulate a Role-Specific Interview:** Upload File 1 + File 2 alongside a job description to practice both your strongest STAR stories and tough questions targeting your skill gaps.

---

## Using CareerCrucible as a College Student or Career Changer

No full-time corporate work history yet? You can adapt the templates cleanly using academic, project, and campus experience:

* **Map Projects & Campus Roles to `experience:` and `open_source:`:** Include capstone projects, research labs, hackathons, TA/tutoring roles, campus clubs, or part-time jobs (these make great ownership and teamwork STAR stories).
* **Follow the Proof Rule for Class Skills:** Rate a skill `weight: 4` if you built a multi-week capstone or personal project with it, `weight: 3` if you used it in coursework or labs, and `weight: 1–2` (omitted from resumes) if it was only covered briefly in lectures.
* **Set `max_pages: 1`:** Update `max_pages: 1` in your file settings and `candidate_handoff_plan.md`, and place `education:` above projects/experience on your generated resume.
* **See a Full Working Example:** Check out **`examples/student-entry-level/`** for a complete 1-page internship dataset.
