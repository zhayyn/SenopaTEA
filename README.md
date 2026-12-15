# SenopaTEA v2.0 — Security-First Autonomous Multi-Agent DevOps Framework

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Security](https://img.shields.io/badge/Security-OWASP%20Top%2010%202021-green.svg)](.agents/security_policy.md)

**SenopaTEA** (*SenoPati TEA — The Evilsign Army*) is a declarative, security-first multi-agent orchestration specification that structures AI-assisted software delivery into isolated planning, building, auditing, and deployment roles. It solves the risk of unguarded autonomous code generation by enforcing role separation, command whitelists, OWASP Top 10 checks, and mandatory human approval gates before any specification build or terminal execution.

---

## Core Features

- **4 Role-Isolated Agent Personas (`DevOpsAgents.md` & `.agents/agents.md`):**
  - **`@pm` (Lead Architect):** Translates user requirements into `production_artifacts/Technical_Specification.md` with threat modeling and an OWASP checklist; strictly prohibited from writing application code or executing commands.
  - **`@engineer` (Polyglot Builder):** Generates application source code exclusively inside `app_build/` using parameterized SQL, input validation, output encoding, and `.env` secret placeholders.
  - **`@qa` (Security & Logic Auditor):** Audits `app_build/` against OWASP Top 10 categories, hardcoded secret patterns, and package vulnerabilities (`npm audit`, `pip-audit`, `composer audit`).
  - **`@devops` (Deployment Wizard):** Executes only whitelisted local setup/run commands inside `app_build/` behind explicit human `YES` approval gates and `--dry-run` support.
- **5-Layer Defense-in-Depth Security Policy (`.agents/security_policy.md`):** Enforces pre-validation rejection criteria, zero-trust input handling, least-privilege directory scoping, blocked destructive commands (`rm -rf`, `sudo`, `curl | bash`, `git push`, privileged Docker), and emergency `STOP`/`ABORT` halts.
- **Versioned Reference History:** Preserves the original `v1-original` reference branch alongside the hardened `v2.0` specification on `main`.

---

## Tech Stack & Architecture

- **Format:** Markdown & YAML declarative agent rules, skill protocols, and security policies compatible with AI coding agents and IDE agent workspaces.
- **Target Output Stacks Supported by Agent Rules:** Node.js / Bun / TypeScript, Python, PHP (Laravel / CodeIgniter), Go.

```text
SenopaTEA/
├── .agents/
│   ├── agents.md              # Persona boundaries, constraints, and safety checklists
│   └── security_policy.md     # Defense-in-Depth, OWASP Top 10, & prohibited actions
├── app_build/                 # Sandboxed target directory for generated code (@engineer/@devops)
├── production_artifacts/      # Target directory for Technical_Specification.md (@pm)
├── DevOpsAgents.md            # Complete v2.0 execution pipeline (/startcycle) & skill rules
├── .gitignore
├── LICENSE                    # MIT License
└── README.md
```

---

## Prerequisites & Local Usage

1. **Prerequisites:**
   - Any AI coding assistant or multi-agent IDE workspace capable of reading project-level Markdown/`.agents/` instructions.
2. **Clone & Initialize Workspace:**
   ```bash
   git clone https://github.com/zhayyn/SenopaTEA.git
   cd SenopaTEA
   ```
3. **Run the Orchestration Protocol:**
   - Load `DevOpsAgents.md`, `.agents/agents.md`, and `.agents/security_policy.md` into your agent context.
   - Trigger the pipeline using `/startcycle <your application idea>` (or append flags `--dry-run`, `--skip-audit`, `--skip-deploy` as documented in `DevOpsAgents.md`).
   - Review and approve `production_artifacts/Technical_Specification.md` after Phase 1 (`@pm`) and confirm the terminal execution plan before Phase 4 (`@devops`).

---

## Screenshots / Demo

| Artifact / Pipeline Stage | Preview |
| :--- | :--- |
| Multi-Agent Pipeline & Approval Gate Trace | *(Add screenshot or terminal trace here)* |
| Generated `Technical_Specification.md` Sample | *(Add screenshot here)* |

---

## License

This project is licensed under the [MIT License](LICENSE).
