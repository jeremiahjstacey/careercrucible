<!-- file: docs/usecases/README.md -->
# CareerCrucible Use Case Catalog

> **Definition:** A *Use Case* is a discrete behavior an **Actor** takes with CareerCrucible to produce an **explicit, verifiable value**.  
> **Purpose:** Establishes a quantifiable inventory of the toolkit’s current scope (`Realized`) and surfaces concrete gaps (`Partial` / `Backlog`) for `maintainer_handoff_plan.md`.

---

## Actor Definitions

* **Application User *(Session & Orchestration Role)*:** Any user initializing a CareerCrucible session, selecting an active track, bootstrapping or layering plain-text YAML schemas, and enforcing runtime guardrails prior to or across domain workflows.
* **Candidate *(Active Job Seeker & Career Changer)*:** An individual outside a target organization evaluating open roles, auditing skill gaps against market requirements, generating evidence-backed `.docx` resumes, and preparing for gap-targeted interviews.
* **Student / Entry-Level Applicant *(Early-Career Candidate)*:** A college student, bootcamp graduate, or internship seeker translating academic coursework, labs, hackathons, and club leadership into verifiable YAML evidence without formal full-time work history.
* **Hiring Manager *(Role Owner & Team Lead)*:** A team lead defining how their squad actually operates (`team_operating_profile.yaml`), calibrating role requirements against real team and market needs, ranking applicants on verified evidence, and managing ongoing team capability and resilience.
* **Interview Panel *(Calibrated Evaluators)*:** Individual interviewers, technical screeners, and peer evaluators executing blind resume normalization, conducting structured 4-tier interviews, and scoring candidate evidence on calibrated `1–5` rubrics.
* **Employee / Individual Contributor *(Post-Hire Growth)*:** An individual currently employed inside an organization using CareerCrucible’s YAML schemas to align working styles with teammates, log ongoing project telemetry, benchmark internal scope growth, and assemble performance reviews or promotion packets.

---

## Quantifiable Coverage Summary

| Actor | Catalog File | Baseline Anchor | Total | `Realized` | `Partial` | `Backlog` |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **Application User** | [`application_user.md`](application_user.md) | `CAREERCRUCIBLE_PLAN.md`, `shared/` | **6** | 4 | 1 | 1 |
| **Candidate** | [`candidate.md`](candidate.md) | `candidate/` | **8** | 7 | 0 | 1 |
| **Student / Entry-Level Applicant** | [`student_applicant.md`](student_applicant.md) | `candidate/candidate_quickstart.md` | **4** | 3 | 1 | 0 |
| **Hiring Manager** | [`hiring_manager.md`](hiring_manager.md) | `interviewer/`, `docs/beyond-job-hunting.md` | **8** | 7 | 0 | 1 |
| **Interview Panel** | [`interview_panel.md`](interview_panel.md) | `interviewer/hiring_panel_guide.md` | **5** | 4 | 0 | 1 |
| **Employee / Individual Contributor** | [`employee.md`](employee.md) | `docs/beyond-job-hunting.md` | **6** | 4 | 1 | 1 |
| **Total Across All Actors** | — | — | **37** | **29** | **3** | **5** |

---

## Two-Sided Interview Intersection *(Where Actors Meet)*

CareerCrucible’s core thesis is that hiring works best when both sides evaluate the same underlying proof against real operating norms:

| Interaction Stage | Candidate Side | Employer Side (`Hiring Manager` / `Interview Panel`) | Shared Underlying Standard |
| :--- | :--- | :--- | :--- |
| **Role & Culture Fit** | `UC-CN-02` (Company Brief) & `UC-CN-03` (Dual-Axis Fit Score) | `UC-HM-01` (Team Operating Profile) & `UC-HM-04` (Dual-Axis Ranking Matrix) | Capability proof + real day-to-day working style |
| **Evidence Verification** | `UC-CN-05` (STAR Mapping) & `UC-CN-06` (`.docx` Resume) | `UC-IP-01` (Blind Review Normalization) | Metric-backed outcomes (`weight >= 4`) over buzzwords |
| **Live Interview Calibration** | `UC-CN-07` (Gap-Targeted Interview Prep) | `UC-HM-05` (4-Tier Guide) & `UC-IP-03`/`04` (`1–5` Rubric Scoring) | Probing specific evidence gaps rather than trivia |
| **Post-Interview Feedback Loop** | `UC-CN-08` (Post-Interview Debrief) `[Backlog]` | `UC-IP-05` (Bias Audit) & `UC-HM-06` (Debrief Synthesis) `[Backlog]` | Closing the loop with structured telemetry |

---

## Backlog Candidates (`Partial` & `Backlog` Items)

1. **`UC-AU-01` (`Partial`):** Interactive startup track router in `CAREERCRUCIBLE_PLAN.md` so first-time users don't have to hunt through folders.
2. **`UC-AU-02` (`Backlog`):** Guided "interview-to-YAML" bootstrap workflow in `shared/` to eliminate manual YAML syntax friction.
3. **`UC-ST-04` (`Partial`):** Capstone/portfolio project scoping prompt in `candidate/candidate_quickstart.md` for entry-level applicants lacking production metrics.
4. **`UC-CN-08` (`Backlog`):** Post-interview retrospective prompt in `candidate/candidate_handoff_plan.md` to feed real interview outcomes back into YAML telemetry.
5. **`UC-IP-05` (`Backlog`):** Pre-debrief bias and grader-drift audit prompt in `interviewer/hiring_panel_guide.md` to enforce *Evidence-Over-Vibes* on completed `1–5` scorecards.
6. **`UC-HM-06` (`Backlog`):** Post-interview debrief synthesis workflow in `interviewer/hiring_panel_guide.md` to aggregate panelist rubrics against `team_operating_profile.yaml`.
7. **`UC-IC-02` (`Partial`):** Lightweight "quick-log brag entry" prompt in `docs/beyond-job-hunting.md` for continuous telemetry capture.
8. **`UC-IC-04` (`Backlog`):** Internal Individual Development Plan (IDP) syllabus workflow in `docs/beyond-job-hunting.md` tied to next-level role ladders.
