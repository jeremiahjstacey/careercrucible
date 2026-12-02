# Beyond Job Hunting: Organizational & Internal Workflows

Because **SkillSpec** separates structured capability data (`1_core_resume.yaml`, `2_leadership_and_star.yaml`, `3_narratives_and_profiles.yaml`) from generated views, you can reuse the exact same YAML files for internal career growth, team onboarding, and engineering leadership workflows.

---

## 1. Team Onboarding & "How to Work With Me" Bios
Use `shared/3_narratives_and_profiles_template.yaml` to create a living Confluence, Notion, or intranet team charter page that helps new teammates collaborate with you from Day 1.

* **Prompt** *(Upload `1_core_resume.yaml` + `2_leadership_and_star.yaml` + `3_narratives_and_profiles_template.yaml`)*:
  > *"Using my top `weight >= 4` skills, leadership style, and guiding motto, populate `3_narratives_and_profiles.yaml` and render a clean Confluence-ready 'What I Do & How to Work With Me' onboarding page plus an updated LinkedIn About section."*

---

## 2. Performance Reviews & Promotion Packets
Stop scrambling at review time trying to remember what you shipped six months ago. Log achievements into `1_core_resume.yaml` as they happen, then map them against your company's next-level career ladder.

* **Prompt** *(Upload `1_core_resume.yaml` + `2_leadership_and_star.yaml` + Company Career Ladder / Rubric)*:
  > *"Map my highest-priority (`priority: 4–5`) bullets and STAR stories against this next-level engineering/leadership rubric. Draft a structured self-review highlighting quantified business impact, and flag any promotion criteria where I currently lack documented evidence so I can target them next quarter: [paste rubric]"*

---

## 3. Team Skill-Matrix & Bus-Factor Audits
Tech leads, engineering managers, and Scrum Masters can aggregate anonymized `skills:` blocks across a squad to spot single points of failure and plan cross-training.

* **Prompt** *(Upload anonymized `skills:` YAML blocks for 4–10 team members)*:
  > *"Aggregate these anonymized teammate `skills` blocks into a Team Capability Matrix. Highlight: (1) Single-point-of-failure 'bus factor' risks where only one person holds `weight >= 4`, (2) Core team strengths, and (3) Recommended peer-mentoring pairs matching teammates with `weight: 4–5` against teammates listing those skills in `target_upskilling`."*

---

## 4. Calibrating Job Requisitions Before Posting
Before HR publishes a new job posting, managers can synthesize a realistic `role_spec.yaml` that distinguishes true must-haves from wish-list bloat.

* **Prompt** *(Upload blank `1_core_resume_template.yaml` + Rough Hiring Manager Notes + 3–5 Market JDs)*:
  > *"Synthesize a calibrated `role_spec.yaml` from these hiring manager notes and reference postings. Separate true day-one must-have skills (`weight: 5`) from learnable nice-to-haves (`weight: 3`), and draft a concise, inclusive job description anchored to realistic outcomes rather than keyword lists."*
