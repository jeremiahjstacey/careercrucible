# Zero-PII Market & Skill Benchmarking

See which skills employers actually require across your target industry, benchmark role expectations, and build a prioritized learning roadmap—using **5–15 public job postings and zero personal data**.

Because **CareerCrucible** works without any personal resume attached ("Zero-PII" simply means no personal details required), privacy-conscious users, students choosing electives, career changers, and hiring managers can feed public job descriptions into the blank `1_core_resume_template.yaml` file to map real market demand.

---

## How It Works
1. Collect 5–15 target job descriptions for a specific role (e.g., *Platform Engineer*, *Scrum Master*, or *Data Analyst*).
2. Upload the blank **`shared/1_core_resume_template.yaml`** alongside those postings.
3. Ask the LLM to synthesize a **`market_benchmark.yaml`** where skills are weighted by frequency (`weight: 5` = core requirement across 80%+ of postings; `weight: 3` = common differentiator).

---

## Copy-Paste Benchmarking Prompt

*(Upload blank `shared/1_core_resume_template.yaml` + 5–15 Job Descriptions)*
> *"Using the YAML schema in `1_core_resume_template.yaml` (leaving contact and personal history blank), analyze the job descriptions below and synthesize a `market_benchmark.yaml` representing what the market is asking for. Weight each skill from `1–5` based on how frequently and strongly it appears across the postings (`5` = core must-have in almost every post, `4` = frequent requirement, `3` = common differentiator), group them by category, list the top 5 measurable outcomes or industry standards employers expect, and generate a prioritized `target_upskilling` learning roadmap using free resources: [paste 5–15 job descriptions]"*
