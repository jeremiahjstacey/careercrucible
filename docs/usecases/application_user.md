# Actor: Application User *(Session & Orchestration Role)*

* **Baseline Anchor:** `CAREERCRUCIBLE_PLAN.md`, `shared/`, `docs/market-benchmarking.md`, `docs/air-gapped-deployments.md`
* **Role Scope:** Any user initializing a session, managing plain-text YAML schemas, layering context overlays, or enforcing runtime constraints prior to or across domain workflows.

---

## Lifecycle Flow

> **Visual Legend:**
> * **Node Fill:** Slate Gray (`#edf2f7`) = System Foundation & Runtime Orchestration Step
> * **Status Borders & Icons:** `✅ Realized` = Solid Border | `⚠️ Partial` = Dashed Border (`5 5`) | `🚧 Backlog` = Dotted Border (`2 4`)

```mermaid
flowchart TD
    AU(["Application User"])

    subgraph SG_Entry["1. Session Entry"]
        direction TB
        UC01["UC-AU-01: Initialize Session & Select Track [⚠️ Partial]"]
        UC02["UC-AU-02: Bootstrap Baseline YAML [⚠️ Partial]"]
    end

    subgraph SG_Runtime["2. Runtime Orchestration"]
        direction TB
        UC03["UC-AU-03: Layer Context Overlays [✅ Realized]"]
        UC04["UC-AU-04: Resolve Schema & Rule Conflicts [✅ Realized]"]
        UC05["UC-AU-05: Enforce Zero-PII / Air-Gapped Mode [✅ Realized]"]
    end

    subgraph SG_Exit["3. Persistence"]
        direction TB
        UC06["UC-AU-06: Export & Persist Session State [✅ Realized]"]
    end

    AU --> UC01 --> UC02 --> UC03
    UC03 --> UC04 --> UC06
    UC03 --> UC05 --> UC06

    %% Styling Definitions
    classDef actorNode fill:#ffffff,stroke:#4a5568,stroke-width:2px,color:#1a202c,font-weight:bold
    classDef realizedNode fill:#edf2f7,stroke:#4a5568,stroke-width:2.5px,color:#1a202c
    classDef partialNode fill:#edf2f7,stroke:#4a5568,stroke-width:2px,stroke-dasharray: 5 5,color:#1a202c
    classDef backlogNode fill:#edf2f7,stroke:#4a5568,stroke-width:2px,stroke-dasharray: 2 4,color:#1a202c
    classDef groupBox fill:#f7fafc,stroke:#cbd5e0,stroke-width:2px,color:#2d3748

    class AU actorNode
    class UC03,UC04,UC05,UC06 realizedNode
    class UC01, UC02 partialNode
    class SG_Entry,SG_Runtime,SG_Exit groupBox
```

---

## Use Case Catalog

| ID | Behavior (What the Actor Does) | Explicit Value (What the Actor Gets) | Status | Anchor / Backlog Note |
| :--- | :--- | :--- | :--- | :--- |
| **UC-AU-01** | **Initialize Session & Select Track:** Starts a session with `CAREERCRUCIBLE_PLAN.md` and declares their active workflow (`Candidate`, `Hiring Panel`, or `Extended`). | Routes the AI orchestrator into the exact prompt rules and guardrails needed without manual folder hunting. | `⚠️ Partial` | Manual guide selection today; add interactive startup router in `CAREERCRUCIBLE_PLAN.md`. |
| **UC-AU-02** | **Bootstrap Baseline YAML:** Provides raw career notes, an old resume, or a rough job description to populate starter YAML templates. | Eliminates manual YAML syntax and blank-page friction while structuring data into validated plain text. | `⚠️ Partial` | Candidate/IC intake prompts exist (`candidate_quickstart.md` Steps 1–2); add unified `shared/` bootstrap router for `team_operating_profile.yaml`. |
| **UC-AU-03** | **Layer Context Overlays:** Combines base YAML schemas with custom preference files (`candidate_handoff_plan.md`) or target role descriptions. | Customizes tone, formatting, and targeting rules per session without mutating core source-of-truth files. | `✅ Realized` | `CAREERCRUCIBLE_PLAN.md` (Additive merging) |
| **UC-AU-04** | **Resolve Schema & Rule Conflicts:** Reviews and approves/rejects conflict diffs surfaced when overrides collide with baseline constraints (`max_pages`, `max_words_per_bullet`, title integrity). | Prevents silent AI rule-breaking and preserves full human control over hard guardrails before generation. | `✅ Realized` | `CAREERCRUCIBLE_PLAN.md` (Conflict-resolution rules) |
| **UC-AU-05** | **Enforce Zero-PII / Air-Gapped Execution:** Strips personally identifiable information or loads the repo into a local/offline LLM (`Ollama`, `LM Studio`, `vLLM`). | Enables sensitive HR/market analysis without exposing private data to external cloud APIs. | `✅ Realized` | `docs/market-benchmarking.md`, `docs/air-gapped-deployments.md` |
| **UC-AU-06** | **Export & Persist Session State:** Saves updated preferences, handoff notes, or new STAR entries back into plain-text `.md` / `.yaml` files at session end. | Maintains continuity across stateless AI chat sessions so context is never lost. | `✅ Realized` | `candidate/candidate_handoff_plan.md` |
