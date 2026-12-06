# CareerCrucible Use Case Catalog

> **Definition:** A *Use Case* is a discrete behavior an **Actor** takes with CareerCrucible to produce an **explicit, verifiable value**.  
> **Purpose:** Establishes a quantifiable inventory of the toolkit’s current scope (`✅ Realized`) and surfaces concrete gaps (`⚠️ Partial` / `🚧 Backlog`) for `maintainer_handoff_plan.md`.

---

## Actor Definitions

* **Application User *(Session & Orchestration Role)*:** Any user initializing a CareerCrucible session, selecting an active track, bootstrapping or layering plain-text YAML schemas, and enforcing runtime guardrails prior to or across domain workflows.
* **Candidate *(Active Job Seeker & Career Changer)*:** An individual outside a target organization evaluating open roles, translating career-pivot experience, auditing skill gaps against market requirements, generating evidence-backed `.docx` resumes, preparing for gap-targeted interviews, and evaluating offers.
* **Student / Entry-Level Applicant *(Early-Career Candidate)*:** A college student, bootcamp graduate, or internship seeker translating academic coursework, labs, hackathons, and club leadership into verifiable YAML evidence without formal full-time work history.
* **Hiring Manager *(Role Owner & Team Lead)*:** A team lead defining how their squad actually operates (`team_operating_profile.yaml`), calibrating role requirements and job descriptions against real team and market needs, ranking applicants on verified evidence, closing finalists, and managing ongoing team capability and resilience.
* **Interview Panel *(Calibrated Evaluators)*:** Individual interviewers, technical screeners, and peer evaluators executing blind resume normalization or structured evidence ingestion, conducting structured 4-tier interviews, and scoring candidate evidence on calibrated `1–5` rubrics.
* **Employee / Individual Contributor *(Post-Hire Growth)*:** An individual currently employed inside an organization using CareerCrucible’s YAML schemas to align working styles with teammates, log ongoing project telemetry, benchmark internal scope growth or lateral mobility, and assemble performance reviews or promotion packets.

---

## Quantifiable Coverage Summary


| Actor | Catalog File | Baseline Anchor | Total | `✅ Realized` | `⚠️ Partial` | `🚧 Backlog` |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **Application User** | [`application_user.md`](application_user.md) | `CAREERCRUCIBLE_PLAN.md`, `shared/` | **6** | 4 | 2 | 0 |
| **Candidate** | [`candidate.md`](candidate.md) | `candidate/` | **11** | 7 | 0 | 4 |
| **Student / Entry-Level Applicant** | [`student_applicant.md`](student_applicant.md) | `candidate/candidate_quickstart.md` | **4** | 3 | 1 | 0 |
| **Hiring Manager** | [`hiring_manager.md`](hiring_manager.md) | `interviewer/`, `docs/beyond-job-hunting.md` | **12** | 8 | 1 | 3 |
| **Interview Panel** | [`interview_panel.md`](interview_panel.md) | `interviewer/hiring_panel_guide.md` | **6** | 4 | 0 | 2 |
| **Employee / Individual Contributor** | [`employee.md`](employee.md) | `docs/beyond-job-hunting.md` | **7** | 4 | 1 | 2 |
| **Total Across All Actors** | — | — | **46** | **30** | **5** | **11** |


---

## Two-Sided Interview Intersection *(Where Actors Meet)*

CareerCrucible’s core thesis is that hiring works best when both sides evaluate the same underlying proof against real operating norms:

| Interaction Stage | Candidate Side | Employer Side (`Hiring Manager` / `Interview Panel`) | Shared Underlying Standard |
| :--- | :--- | :--- | :--- |
| **Role & Culture Fit** | `UC-CN-02` (Company Brief) & `UC-CN-03` (Dual-Axis Fit Score) | `UC-HM-01` (Team Profile), `UC-HM-12` (Perception Brief), `UC-HM-09` (Calibrated JD) & `UC-HM-04` (Dual-Axis Rank) | Capability proof + real day-to-day working style |
| **Evidence Verification** | `UC-CN-05` (STAR Mapping), `UC-CN-06` (`.docx` Resume) & `UC-CN-09` (Outreach) | `UC-IP-01` (Blind Review) & `UC-IP-06` (Evidence Appendix) `[🚧 Backlog]` | Metric-backed outcomes (`weight >= 4`) over buzzwords |
| **Live Interview Calibration** | `UC-CN-07` (Gap-Targeted Interview Prep) | `UC-HM-05` (4-Tier Guide) & `UC-IP-03`/`04` (`1–5` Rubric Scoring) | Probing specific evidence gaps rather than trivia |
| **Offer & Closing Alignment** | `UC-CN-10` (Offer & Negotiation Brief) `[🚧 Backlog]` | `UC-HM-10` (Candidate Closing & Role-Fit Brief) `[🚧 Backlog]` | Market-benchmarked leveling + explicit team alignment |
| **Post-Interview Feedback Loop** | `UC-CN-08` (Post-Interview Debrief) `[🚧 Backlog]` | `UC-IP-05` (Bias Audit), `UC-HM-06` (Debrief) & `UC-HM-11` (Feedback Digest) `[🚧 Backlog]` | Closing the loop with structured telemetry |

---

## Backlog Candidates (`⚠️ Partial` & `🚧 Backlog` Items — 16 Total)

### Foundation & Entry (`3`)
1. **`UC-AU-01` (`⚠️ Partial`):** Interactive startup track router in `CAREERCRUCIBLE_PLAN.md` so first-time users don't have to hunt through folders.
2. **`UC-AU-02` (`⚠️ Partial`):** Candidate/IC YAML bootstrap prompts exist (`candidate/candidate_quickstart.md` Steps 1–2); add unified `shared/` bootstrap router for `team_operating_profile.yaml`.
3. **`UC-ST-04` (`⚠️ Partial`):** Capstone/portfolio project scoping prompt in `candidate/candidate_quickstart.md` for entry-level applicants lacking production metrics.

### Candidate & Two-Sided Handoffs (`5`)
4. **`UC-CN-08` (`🚧 Backlog`):** Post-interview retrospective prompt in `candidate/candidate_handoff_plan.md` to feed real interview outcomes back into YAML telemetry.
5. **`UC-CN-09` (`🚧 Backlog`):** Evidence-backed outreach & referral message composer in `candidate/candidate_handoff_plan.md` grounded in `UC-CN-03` fit scores.
6. **`UC-CN-10` (`🚧 Backlog`):** Offer evaluation & counter-offer negotiation brief in `candidate/candidate_handoff_plan.md` anchored to `docs/market-benchmarking.md`.
7. **`UC-CN-11` (`🚧 Backlog`):** Cross-domain career-pivot translation workflow in `candidate/candidate_handoff_plan.md` preserving title integrity.
8. **`UC-IP-06` (`🚧 Backlog`):** Structured YAML Evidence Appendix ingestion in `shared/` and `interviewer/hiring_panel_guide.md`.

### Employer & Hiring Panel (`5`)
9. **`UC-HM-09` (`⚠️ Partial`):** Calibrated JD prompt exists in `docs/beyond-job-hunting.md` (Section 4); link `team_operating_profile.yaml` and add 3–5 recruiter phone-screen questions in `interviewer/hiring_panel_guide.md`.
10. **`UC-IP-05` (`🚧 Backlog`):** Pre-debrief bias and grader-drift audit prompt in `interviewer/hiring_panel_guide.md` to enforce *Evidence-Over-Vibes* on completed `1–5` scorecards.
11. **`UC-HM-06` (`🚧 Backlog`):** Post-interview debrief synthesis workflow in `interviewer/hiring_panel_guide.md` to aggregate panelist rubrics against `team_operating_profile.yaml`.
12. **`UC-HM-10` (`🚧 Backlog`):** Candidate closing & role-fit brief in `interviewer/hiring_panel_guide.md` mapping team strengths to finalist goals.
13. **`UC-HM-11` (`🚧 Backlog`):** HR-safe, rubric-grounded candidate rejection feedback digest in `interviewer/hiring_panel_guide.md`.

### Post-Hire Growth (`3`)
14. **`UC-IC-02` (`⚠️ Partial`):** Lightweight "quick-log brag entry" prompt in `docs/beyond-job-hunting.md` for continuous telemetry capture.
15. **`UC-IC-04` (`🚧 Backlog`):** Internal Individual Development Plan (IDP) syllabus workflow in `docs/beyond-job-hunting.md` tied to next-level role ladders.
16. **`UC-IC-07` (`🚧 Backlog`):** Internal mobility / lateral squad fit audit in `docs/beyond-job-hunting.md` comparing employee YAML against internal `team_operating_profile.yaml` files.
