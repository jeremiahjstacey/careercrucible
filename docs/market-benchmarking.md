# Zero-PII Market & Skill Benchmarking

You do **not** need to upload your personal resume—or any personal information ("Zero-PII")—to get value from **CareerCrucible**. Privacy-conscious users, students choosing electives, career changers, and hiring managers can paste **5–15 public job postings** alongside the blank `1_core_resume_template.yaml` file to see exactly what skills and outcomes employers are asking for right now.

---

## How It Works
1. Collect 5–15 target job descriptions for a specific role (e.g., *Platform Engineer*, *Scrum Master*, or *Data Analyst*).
2. Upload the blank **`shared/1_core_resume_template.yaml`** alongside those postings.
3. Ask the AI to synthesize a **`market_benchmark.yaml`** profile where skills are ranked by how often they appear (`weight: 5` = core must-have across 80%+ of postings; `weight: 3` = common differentiator).

---

## Copy-Paste Benchmarking Prompt

*(Upload blank `shared/1_core_resume_template.yaml` + 5–15 Job Descriptions)*
> *"Using the YAML schema in `1_core_resume_template.yaml` (leaving contact and personal history blank), analyze the job descriptions below and synthesize a `market_benchmark.yaml` representing what the market is asking for. Weight each skill from `1–5` based on how frequently and strongly it appears across the postings (`5` = core must-have in almost every post, `4` = frequent requirement, `3` = common differentiator), group them by category, list the top 5 measurable outcomes or industry standards employers expect, and generate a prioritized `target_upskilling` learning roadmap using free resources: [paste 5–15 job descriptions]"*
