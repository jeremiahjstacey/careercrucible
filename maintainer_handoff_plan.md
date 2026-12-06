# CareerCrucible — Maintainer Governance & Backlog Overlay
**Release Baseline:** `dev`

**Role & Activation:** Layer this file alongside `CAREERCRUCIBLE_PLAN.md` during maintainer working sessions to activate full GitHub backlog governance, structured diff generation, and multi-track architectural audits. *(Everyday job seekers and hiring panels do not need to load this file.)*

---

## 1. Maintainer Issue Generation & Packaging Rules

1. **Conventional Commit Titles & Dynamic Multi-Labeling:**
   * Format titles as `<type>(<scope>): <concise imperative summary>` (e.g., `feat(guardrails): ...`, `chore(repo-ops): ...`, `concept(hiring-panel): ...`).
   * Map affected areas dynamically to canonical labels (`orchestrator`, `guardrails`, `candidate-workflow`, `hiring-panel`, `upskilling`, `interview-prep`, `benchmarking-docs`, `repo-ops`, `concept`) and place `### Suggested Labels` at the bottom of the issue body.
   * **Opt-In Local Commit Hook:** Maintainers can enforce this format locally before pushing to `main` by running `git config core.hooksPath .githooks` once (zero impact on external contributors).
2. **Single-Form Routing (`issue.yml`):**
   * Format both actionable issues (with drop-in Markdown/YAML diffs) and exploratory concepts to paste cleanly into `.github/ISSUE_TEMPLATE/issue.yml`, applying functional domain labels (and `concept` for exploratory ideas) during triage.
   * Include exact before/after context lines (and split multi-section blocks cleanly without nested code fences) so diffs apply without ambiguity.
3. **Cross-Track Symmetry Audit & Parent-Epic Packaging (`#7`, `#24`–`#26`):**
   * Whenever a capability is scoped for the Candidate Track (`candidate-workflow`) or Hiring Panel Track (`hiring-panel`), evaluate whether a grounded counterpart belongs on the opposite track without forcing artificial mirrors.
   * When both tracks have grounded deliverables, create a **Parent epic** (`feat(orchestrator): two-sided ...`) and link the Candidate Track and Hiring Panel Track tickets beneath it via **Set parent / Sub-issues**.
4. **Tool-Boundary & Pseudo-Code Labeling:** When generating repository config files in chat environments with output filters, export clean downloadable files or use explicit placeholders—and always prefix non-runnable logic explanations outside the maintainer's primary daily stack with [CONCEPTUAL PSEUDO-CODE — DO NOT COPY-PASTE]
---

## 2. GitHub Issues Lifecycle & Lineage Hygiene (`#28`)

1. **Execution Sequencing (`Blocked by`):** Link hard prerequisite issues via `Blocked by` in the Relationships sidebar before starting implementation.
2. **Concept-to-Issue Derivation (`Derived from #<id>`):**
   * **Reject:** Close declined `concept` issues as **Not Planned** (`reason:"not planned"`) while keeping the `concept` label for conversion metrics.
   * **Approve & Derive (Create Child First):** When approving a `concept` (or logging follow-on scope discovered during an `issue`), **create the derived `issue.yml` issue first**, include `Derived from #<id>` in the new issue body, and **then** close the originating `concept` as **Completed** (`reason:completed`).

---

## 3. Branch Protection & Contribution Model (`#45`)

* **`main` Ruleset (`main-basic-safety`):** Active on default branch (`main`) with **Restrict deletions** and **Block force pushes** enabled. Mandatory PR reviews and blocking CI status checks remain **disabled** during single-maintainer trunk-based development so direct pushes to `main` stay unblocked.
* **Issues-Only Contribution Model:** Direct external Pull Requests are not accepted during pre-1.0 maintainer curation. All bug reports, prompt edge cases, and feature concepts are routed through `.github/ISSUE_TEMPLATE/issue.yml` so changes are vetted for schema parity and OPSEC before landing on `main`.
