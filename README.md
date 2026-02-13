---
jupytext:
  formats: md:myst
  text_representation:
    extension: .md
    format_name: myst
    format_version: 0.13
    jupytext_version: 1.18.1
kernelspec:
  name: bash
  display_name: Bash
  language: bash
---

# **AI Code Generation Engineering**

Good to meet you. Building a verifiable code generation fabric is a **systems problem**, not just an AI one. 

# Curriculum Roadmap

| Phase | Title                          | Focus                                      | Hands-On Goal |
|-------|--------------------------------|--------------------------------------------|---------------|
| 1     | Structured Code Manipulation   | Parsing and transforming code safely       | CLI tool for AST-based refactoring of “smelly” Python |
| 2     | Static and Dynamic Verification| “Never Trust” layer for generated code     | Validation gate with Mypy + Hypothesis |
| 3     | Secure Execution & Sandboxing  | Safe runtime for untrusted code            | Podman-based “Execution Chamber” with seccomp |
| 4     | Agentic Orchestration & Feedback Loops | Closing the LLM ↔ verification loop | Full agent fabric with self-correction |

# Goal
Move decisively **from “Prompt Engineering” to “Structural Verification.”** Treat every LLM output as a syntactic hypothesis—not code—until it survives 
- **parsing**, 
- **typing**, 
- **testing**, and 
- **sandboxing**.

# Logistics
- **Time**: 1–2 hours daily  
- **Pacing**: Depth-first; progression gated by verified mastery  
- **Stack**: `libcst`, `ast`, `ast-grep`, `Semgrep`, `Hypothesis`, `Podman`, `Pydantic`, etc.
