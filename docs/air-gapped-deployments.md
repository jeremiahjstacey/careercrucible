# Running CareerCrucible in Air-Gapped & Intranet Environments

> **In Plain English:** *"Air-gapped"* simply means running AI tools inside a locked-down corporate or government network with no outside internet access. Because **CareerCrucible** is just plain-text YAML and Markdown files, HR teams and employees can use it on internal company AI tools without sending sensitive career or applicant data to public cloud servers.

**CareerCrucible** is designed with **zero external dependencies**—no cloud APIs, no Python/Node package installs, no LaTeX compilers, and no third-party SaaS plugins. Every workflow runs natively on plain-text YAML and Markdown inside local LLMs (e.g., Ollama, vLLM, LM Studio) or restricted corporate intranet chat interfaces.

---

## What Works Natively vs. Offline Adjustments

| Workflow | Offline / Intranet Behavior | Recommended Adjustment |
| :--- | :--- | :--- |
| **Resume Normalization, Fit Scoring & Tailoring** | **100% Native** | Self-contained in chat context; works identically offline. |
| **Hiring Panel Normalization & Calibration** | **100% Native** | Ideal for HR and engineering teams prohibited from sending candidate PII to public cloud tools. |
| **Skill Gap & Upskilling Discovery** | **Works from model weights (no live URL checks)** | Without internet access, offline models cannot verify live URLs. Ask the model to output **skill topics, official documentation names, or internal LMS/guild subjects** rather than clickable links. |
| **`.docx` Document Export** | **Depends on chat sandbox** | If your intranet chat UI lacks a Python file-generation sandbox, instruct the model to output **clean Markdown** and convert locally via Word or Pandoc. |
| **Smaller Local Models (7B–14B parameters)** | **High reliability via modular files** | Upload **only** the specific YAML file(s) listed in the Upload Matrix rather than pasting everything at once to keep context windows lean. |

---

## Dual-File OPSEC Pattern for Restricted Environments
If you work on proprietary, regulated, or classified programs:
1. Maintain a **private internal `1_core_resume_internal.yaml`** on your approved intranet LLM with full project context to generate internal promotion packets, transfer applications, and Confluence bios.
2. Maintain a **sanitized external `1_core_resume_public.yaml`** with generalized metrics and industry-standard synonyms (`keyword_translations`) for external job applications.
