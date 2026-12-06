# CareerCrucible Hiring Architecture (Full 46-Use-Case Scope)


## Candidate Workflow

1. **Preparation & Positioning.** Defining your target roles, setting non-negotiables (pay, location, schedule), and building your core assets (master resume, LinkedIn profile, portfolio).
2. **Sourcing & Discovery.** Identifying open roles on job boards, company career pages, and industry networks, while filtering out low-ROI or stale postings.
3. **Application & Outreach.** Tailoring your resume, submitting formal applications, and sending targeted networking messages or requesting referrals to get eyes on your profile.
4. **Screening.** Completing initial recruiter phone screens, automated skills assessments, or one-way video interviews to verify basic fit and salary alignment.
5. **Core Interviews.** Going through deep-dive rounds with the hiring manager, potential teammates, and cross-functional stakeholders (often including behavioral questions, case studies, or technical tests).
6. **Final Vetting & Offer.** Completing executive or final-round chats, background/reference checks, and receiving a formal verbal or written job offer.
7. **Negotiation & Acceptance.** Reviewing total compensation (base pay, benefits, PTO, start date), negotiating terms, signing the offer letter, and wrapping up other active pipelines.

---

## Employer Hiring Workflow

1. **Intake & Calibration.** The recruiter and hiring manager meet to align on "must-have" vs. "nice-to-have" skills, finalize the job description, build an interview scorecard, and assign who on the team will interview for what.
2. **Sourcing & Posting.** Publishing the role internally (many companies are required to give current employees a 3–7 day head start), posting to the company career site and external job boards, and proactively headhunting passive candidates on LinkedIn.
3. **Application Review & Screening.** Filtering incoming resumes via ATS knockout questions and recruiter review, followed by 20-to-30-minute recruiter phone screens to verify baseline qualifications, work authorization, and salary expectations.
4. **Core Assessments & Interviews.** Conducting structured interviews with the hiring manager, peers, and cross-functional partners, often paired with technical tests, case studies, or work samples.
5. **Debrief & Selection.** The hiring team meets to review interview scorecards, compare finalists, mitigate bias, and reach consensus on a top choice (and usually a backup candidate).
6. **Offer Approval & Extension.** Securing final compensation sign-off from HR/Finance, extending a verbal offer, negotiating terms if needed, and issuing the formal written offer letter.

---

## Implementation Status Visual Legend

To distinguish current toolkit capabilities from planned backlog additions inside the Mermaid diagrams, each CareerCrucible injection node carries both an **explicit status badge** and a **unique border style**:

| Implementation State | Node Badge | Border Style | Meaning |
| :--- | :---: | :--- | :--- |
| **Fully Implemented** | `[✅ Realized]` | **Solid thick border** (`2.5px`) | Prompt workflow and schema rules exist in the repository today. |
| **Partially Implemented** | `[⚠️ Partial]` | **Dashed border** (`5 5`) | Core schema or adjacent prompt exists, but needs dedicated prompt polish. |
| **Not Implemented** | `[🚧 Backlog]` | **Dotted border** (`2 4`) | Planned use case identified to close workflow gaps; not yet built. |

---

## CareerCrucible Value Injection Architecture

```mermaid
flowchart TD
    %% ==========================================
    %% CANDIDATE TRACK & TOOL INJECTIONS
    %% ==========================================
    subgraph CandidateSide ["Candidate Side (Job Seeker & Post-Hire)"]
        C1["1. Preparation & Positioning"]
        CC_Prep_R["[✅ Realized]<br/>UC-CN-01: Discover Target Roles<br/>UC-CN-05: Map STAR Stories to Competencies"]
        CC_Prep_B["[🚧 Backlog]<br/>UC-CN-11: Translate Cross-Domain Pivot Experience"]
        
        C2["2. Sourcing & Discovery"]
        CC_Eval_R["[✅ Realized]<br/>UC-CN-02: Company Brief<br/>UC-CN-03: Dual-Axis Fit Scoring<br/>UC-CN-04: Skill-Gap Syllabus"]
        
        C3["3. Application & Outreach"]
        CC_App_R["[✅ Realized]<br/>UC-CN-06: Evidence-Backed .docx Resume"]
        CC_App_B["[🚧 Backlog]<br/>UC-CN-09: Evidence-Backed Outreach & Referral Notes"]
        
        C4["4. Screening"]
        C5["5. Core Interviews"]
        CC_Int_R["[✅ Realized]<br/>UC-CN-07: Gap-Targeted Interview Prep"]
        CC_Int_B["[🚧 Backlog]<br/>UC-CN-08: Post-Interview Debrief & Feedback"]
        
        C6["6. Final Vetting & Offer"]
        C7["7. Negotiation & Acceptance"]
        CC_Offer_B["[🚧 Backlog]<br/>UC-CN-10: Benchmark Offer & Negotiation Brief"]
        
        CC_Post_R["[✅ Realized]<br/>UC-IC-01: Personal 'How to Work With Me' Bio"]
        CC_Post_P["[⚠️ Partial]<br/>UC-IC-02: Ongoing STAR Telemetry"]

        C1 --- CC_Prep_R --- CC_Prep_B --> C2
        C2 --- CC_Eval_R --> C3
        C3 --- CC_App_R --- CC_App_B --> C4
        C4 --> C5
        C5 --- CC_Int_R --- CC_Int_B --> C6
        C6 --> C7
        C7 --- CC_Offer_B -. "Hired" .-> CC_Post_R --- CC_Post_P
    end

    %% ==========================================
    %% EMPLOYER TRACK & TOOL INJECTIONS
    %% ==========================================
    subgraph EmployerSide ["Employer Side (Hiring Manager & Panel)"]
        E1["1. Intake & Calibration"]
        CC_Cal_R["[✅ Realized]<br/>UC-HM-01: Team Operating Profile<br/>UC-HM-02: Market Benchmark<br/>UC-HM-03: Scope Drift Audit<br/>UC-HM-12: Perception vs. Team Reality Brief"]
        
        E2["2. Sourcing & Posting"]
        CC_PostJob_P["[⚠️ Partial]<br/>UC-HM-09: Compile Calibrated JD & Screen Questions"]
        
        E3["3. Application Review & Screening"]
        CC_Screen_R["[✅ Realized]<br/>UC-IP-01: Blind Resume Normalization<br/>UC-HM-04: Dual-Axis Candidate Ranking"]
        CC_Screen_B["[🚧 Backlog]<br/>UC-IP-06: Ingest Structured Evidence Appendix"]
        
        E4["4. Core Assessments & Interviews"]
        CC_Panel_R["[✅ Realized]<br/>UC-HM-05: 4-Tier Interview Guide<br/>UC-IP-02/03/04: Gap Probes & 1-5 Rubric"]
        
        E5["5. Debrief & Selection"]
        CC_Debrief_B["[🚧 Backlog]<br/>UC-IP-05: Audit Panelist Scores for Bias<br/>UC-HM-06: Synthesize Debrief & Hire Signal<br/>UC-HM-11: HR-Safe Candidate Feedback Digest"]
        
        E6["6. Offer Approval & Extension"]
        CC_Close_B["[🚧 Backlog]<br/>UC-HM-10: Candidate Closing & Role-Fit Brief"]
        
        CC_Team_R["[✅ Realized]<br/>UC-HM-08: 'How to Work With Me' Team Charter<br/>UC-HM-07: Squad Bus-Factor Audit"]

        E1 --- CC_Cal_R --> E2
        E2 --- CC_PostJob_P --> E3
        E3 --- CC_Screen_R --- CC_Screen_B --> E4
        E4 --- CC_Panel_R --> E5
        E5 --- CC_Debrief_B --> E6
        E6 --- CC_Close_B -. "Hired" .-> CC_Team_R
    end

    %% ==========================================
    %% CROSS-WORKFLOW CONVERSATION BRIDGES
    %% ==========================================
    CC_PostJob_P -. "Calibrated JD Published" .-> C2
    CC_App_R & CC_App_B -. "Structured Evidence & Referral" .-> CC_Screen_R & CC_Screen_B
    E3 <--> |"Calibrated Screen"| C4
    CC_Panel_R <--> |"Calibrated 4-Tier Interview"| CC_Int_R
    CC_Debrief_B -. "Constructive Digest" .-> CC_Int_B
    CC_Close_B <--> |"Offer & Negotiation"| CC_Offer_B
    CC_Post_R <--> |"Shared Operating Norms"| CC_Team_R

    %% ==========================================
    %% STYLING DEFINITIONS
    %% ==========================================
    classDef candidateNode fill:#e8f1fb,stroke:#2b6cb0,stroke-width:2px,color:#1a365d
    classDef employerNode fill:#e6f4ea,stroke:#2f855a,stroke-width:2px,color:#1c4532
    
    %% Status-Specific Tool Styles
    classDef toolRealized fill:#fefcbf,stroke:#b7791f,stroke-width:2.5px,color:#744210,font-weight:bold
    classDef toolPartial fill:#feebc8,stroke:#dd6b20,stroke-width:2.5px,stroke-dasharray: 5 5,color:#7b341e,font-weight:bold
    classDef toolBacklog fill:#fff5f5,stroke:#c53030,stroke-width:2px,stroke-dasharray: 2 4,color:#742a2a,font-weight:bold
    
    classDef candidateGroup fill:#f7fafc,stroke:#90cdf4,stroke-width:2px,color:#2b6cb0
    classDef employerGroup fill:#f7fafc,stroke:#9ae6b4,stroke-width:2px,color:#2f855a

    class C1,C2,C3,C4,C5,C6,C7 candidateNode
    class E1,E2,E3,E4,E5,E6 employerNode
    
    class CC_Prep_R,CC_Eval_R,CC_App_R,CC_Int_R,CC_Post_R,CC_Cal_R,CC_Screen_R,CC_Panel_R,CC_Team_R toolRealized
    class CC_Post_P,CC_PostJob_P toolPartial
    class CC_Prep_B,CC_App_B,CC_Int_B,CC_Offer_B,CC_Screen_B,CC_Debrief_B,CC_Close_B toolBacklog
    
    class CandidateSide candidateGroup
    class EmployerSide employerGroup
```

---

## How CareerCrucible Clarifies & Accelerates the Conversation

* **Shared Dual-Axis Language (`UC-CN-03` ↔ `UC-HM-04`):** Both sides evaluate fit using the exact same two axes—**verified technical/metric proof** and **working-style alignment** (`team_operating_profile.yaml` vs. `3_narratives_and_profiles.yaml`)—eliminating keyword-stuffing noise.
* **End-to-End Posting & Evidence Continuity (`UC-HM-09` & `UC-IP-06`):** Calibrated JDs and recruiter screen questions (`UC-HM-09`) ensure the job posting matches real team needs, while optional structured evidence appendices (`UC-IP-06`) prevent lossy resume translation.
* **Symmetric Interview Calibration (`UC-CN-07` ↔ `UC-HM-05` / `UC-IP-03`):** Candidates prep specifically for their evidence gaps while the interview panel probes those exact gaps using a structured `1–5` rubric.
* **Closed-Loop Feedback & Offer Alignment (`UC-HM-10`/`11` ↔ `UC-CN-08`/`10`):** Constructive rubric digests (`UC-HM-11`) inform post-interview retrospectives (`UC-CN-08`), while role-fit closing briefs (`UC-HM-10`) and market-grounded offer benchmarks (`UC-CN-10`) turn final negotiations into transparent conversations.
* **Post-Hire Continuity (`UC-IC-01` ↔ `UC-HM-08`):** Once an offer is accepted, the same YAML schemas bridge hiring into onboarding via matching *"How to Work With Me"* charters.
