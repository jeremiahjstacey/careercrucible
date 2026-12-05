# Beyond Job Hunting: Career Growth & Team Workflows

Because **CareerCrucible** stores your real skills, metrics, and work style in simple, reusable plain-text files (`1_core_resume.yaml`, `2_leadership_and_star.yaml`, and `3_narratives_and_profiles.yaml`), you don't have to stop using them once you land a job.

You can reuse the exact same files for performance reviews, team onboarding, skill-gap planning, and updating outdated job descriptions—without starting from a blank page.

---

## 1. Team Onboarding & "How to Work With Me" Bios
Use `shared/3_narratives_and_profiles_template.yaml` to create a living Confluence, Notion, or intranet team charter page that helps new teammates collaborate with you from Day 1. *(Haven't filled out File 2 or File 3 yet? Run the 5-question **Interactive Work-Style Discovery Intake** in `candidate/candidate_handoff_plan.md` first so the AI captures your real collaboration habits without guessing.)*

* **Prompt** *(Upload `1_core_resume.yaml` + `2_leadership_and_star.yaml` + `3_narratives_and_profiles_template.yaml`)*:
  > *"Using my top `weight >= 4` skills, leadership style, and guiding motto, populate `3_narratives_and_profiles.yaml` and render a clean Confluence-ready 'What I Do & How to Work With Me' onboarding page plus an updated LinkedIn About section."*

---

## 2. Performance Reviews & Promotion Packets
Stop scrambling at review time trying to remember what you shipped six months ago. Log achievements into `1_core_resume.yaml` as they happen, then map them against your company's next-level career ladder or promotion rubric.

* **Prompt** *(Upload `1_core_resume.yaml` + `2_leadership_and_star.yaml` + Company Career Ladder / Rubric)*:
  > *"Map my highest-priority (`priority: 4–5`) bullets and STAR stories against this next-level engineering/leadership rubric. Draft a structured self-review highlighting quantified business impact, and flag any promotion criteria where I currently lack documented evidence so I can target them next quarter: [paste rubric]"*

---

## 3. Team Skill-Matrix & Single-Point-of-Failure Audits
Tech leads, engineering managers, and Scrum Masters can combine anonymized skill lists across a squad to spot **"bus-factor" risks** (critical systems or tools that only one person knows how to support) and plan peer mentoring.

* **Prompt** *(Upload anonymized `skills:` YAML blocks for 4–10 team members)*:
  > *"Aggregate these anonymized teammate `skills` blocks into a Team Capability Matrix. Highlight: (1) Single-point-of-failure 'bus factor' risks where only one person holds `weight >= 4`, (2) Core team strengths, and (3) Recommended peer-mentoring pairs matching teammates with `weight: 4–5` against teammates listing those skills in `target_upskilling`."*

---

## 4. Calibrating Job Postings Before Hiring
Before HR publishes a new job opening, managers can turn rough hiring notes and sample postings into a realistic role profile (`role_spec.yaml`) that separates true Day-1 must-haves from wish-list buzzwords.

* **Prompt** *(Upload blank `1_core_resume_template.yaml` + Rough Hiring Manager Notes + 3–5 Market JDs)*:
  > *"Synthesize a calibrated `role_spec.yaml` from these hiring manager notes and reference postings. Separate true day-one must-have skills (`weight: 5`) from learnable nice-to-haves (`weight: 3`), and draft a concise, inclusive job description anchored to realistic outcomes rather than keyword lists."*

---

## 5. Role Evolution Audits & Ground-Truth Job Descriptions

Over several years in a role, high performers naturally take on broader responsibilities, cross-team leadership, and higher-stakes ownership while their official HR title and hiring job description stay frozen in time. **CareerCrucible** helps both employees and managers document that invisible growth—and write realistic job descriptions reflecting the work actually being done today.

### For Employees: Build a Promotion or Title-Alignment Case
*(Upload `1_core_resume.yaml` + `2_leadership_and_star.yaml` + Your Original Hiring JD + Optional Next-Level JD)*
> *"Compare my current verified achievements, `functional_roles`, and `weight >= 4` skills in `1_core_resume.yaml` and `2_leadership_and_star.yaml` against my original hiring job description below. Identify:
> 1. **Core Duties Mastered:** Original responsibilities I now execute routinely.
> 2. **Net-New Scope & Leadership:** High-impact work, cross-team governance, or mentoring I perform that was never part of my original role.
> 3. **Next-Level Alignment:** If a next-level job description is provided, map which next-level criteria I already meet with verified evidence—and output a concise 1-page Scope Evolution Brief I can review with my manager: [paste original JD + optional next-level JD]"*

### For Managers & Recognition: Write a Ground-Truth Job Description
*(Upload `1_core_resume.yaml` + `2_leadership_and_star.yaml` + Optional Existing HR JD)*
> *"Using the verified achievements, `functional_roles`, `weight >= 4` skills, and `core_competencies` in `1_core_resume.yaml` and `2_leadership_and_star.yaml` (stripping out personal names and proprietary program details), draft a realistic, ground-truth Job Description reflecting the work actually being performed in this role. Include:
> 1. **Role Summary & Functional Scope:** What the person truly owns day-to-day.
> 2. **Core Responsibilities:** Derived directly from high-priority (`priority >= 4`) verified outcomes.
> 3. **Required vs. Preferred Skills:** Anchored to `weight: 5` (must-have) and `weight: 3–4` (preferred) technical and behavioral competencies.
> 4. **Delta Report (if an existing HR JD is pasted below):** A side-by-side summary of where the previous job posting was outdated or missing key recognition-worthy duties: [optional: paste existing HR JD]"*
