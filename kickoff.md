# 🧹 BleachBit — Agent Kickoff Guide

![Project](https://img.shields.io/badge/Sentinel--Labs-BleachBit-0A66C2?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active%20Fork-brightgreen?style=flat-square)
![Stack](https://img.shields.io/badge/Python-3.10%2B%20%7C%20CleanerML-blue?style=flat-square)

> [!IMPORTANT]
> Be 100% honest and transparent. Read the referenced files completely. Keep summaries concise, precise, and code-focused with zero filler.
>
> **Target Project:** `D:\Sentinel-Labs\Bleachbit\` (Strict Boundary: All edits, code, and temp/staging files belong strictly inside this folder. Never touch or pollute `D:\Sentinel-Labs\` root).

## 📋 Mandatory First Actions

1. **Read Root Directive:** `D:\Sentinel-Labs\.agents\AGENTS.md`
2. **Read Master Project Guide:** `D:\Sentinel-Labs\Bleachbit\README.md`
3. **Read Architecture Truth:** `D:\Sentinel-Labs\Bleachbit\bleachbit\Action.py` and `D:\Sentinel-Labs\Bleachbit\bleachbit\CleanerML.py`
4. **Read Windows Integration:** `D:\Sentinel-Labs\Bleachbit\bleachbit\Windows.py` and `D:\Sentinel-Labs\Bleachbit\windows\setup.py`
5. **Read Cleaners Definition Catalog:** Consult `D:\Sentinel-Labs\Bleachbit\cleaners\` for existing XML cleaner implementations.
6. **Load Centralized Skills:** Scan `D:\Sentinel-Labs\.agents\skills.json` and `D:\Sentinel-Labs\.agents\skills\` for registered Python/cleaning capabilities before authoring code.

## 🛡️ Guidelines

- **Enterprise Grade:** Exceed industry standards in Python 3.10+ architecture, cross-platform privacy cleaning, and robust XML CleanerML schemas.
- **64-Bit & Multi-Threaded Concurrency:** All code, workers, and background scanners MUST be 64-bit and parallel (`ThreadPoolExecutor` / Background Worker queues in `bleachbit/Worker.py`). Heavy disk walks, SQLite operations, and regex matching MUST not block the UI or CLI event loops.
- **Core Invariants & Safety Locks:** Strictly uphold whitelisting (`whitelisted()`), file protection (`ProtectedPath.py`), and non-destructive previews. When modifying or adding cleaners, always test both `--preview` and `--clean`.
- **Temp Artifact Planning Mandate:** Never dump monolithic plans or lengthy logs in chat. Write comprehensive plans to `D:\Sentinel-Labs\Bleachbit\temp\<task_name>_plan.md` and provide a concise summary with clickable file link in chat.
- **Approval Gate:** Announce natural language `WHAT`/`WHY` and wait for explicit user approval (`GO` / `Proceed` / `Approved`) before modifying files or executing commands.
- **Anti-Scope-Creep:** Complete the current approved task 100% before proposing or adding further improvements.
- **Requirement Traceability & Code Integrity:** Maintain 100% traceability for all requirements (never silently omit or drop). Locate and wire existing implementations without creating dummy wrappers. Clean up all stubs and never recreate deleted logic.
- **Workspace Containment & Tooling Hierarchy:** Reusable fleet tools belong in `D:\Sentinel-Labs\tools\`. Bleachbit project-only scripts belong in `Bleachbit\windows\` or `Bleachbit\tools\`. All temporary orchestration scripts, test harnesses, and staging logs MUST reside strictly under `Bleachbit\temp\`.
- **Response Discipline:** Concise, code-focused, zero drive-by refactoring, token-efficient. If critical ambiguity exists, ask for clarification immediately.

> [!CAUTION]
> **Non-Negotiable Precedence & Anti-Silent Decision Directive:** In case of any conflict or ambiguity between external skills (Matt Pocock, Addy Osmani) and the rules in `AGENTS.md` or `kickoff.md`, `AGENTS.md` and `kickoff.md` **STRICTLY OVER-RULE** the skills without exception. The agent is strictly prohibited from making silent or autonomous decisions. In case of any conflict, divergence, or doubt, the agent MUST stop and ask the user for explicit clarification. Scratch artifacts and plans must reside strictly in `<project>\temp\`, mutating Git actions require explicit approval (`GO`), and credentials must use `.astra`.

## 🧪 Canonical Run & Test Commands

| Action | Command |
|---|---|
| CLI Help | `python bleachbit.py --help` |
| CLI Preview | `python bleachbit.py --preview <cleaner>.<option>` |
| CLI Clean | `python bleachbit.py --clean <cleaner>.<option>` |
| Run Test Suite | `make tests` or `pytest tests/` |
| Linting | `make lint` or `flake8 bleachbit/` |

State readiness for Bleachbit and await user instructions or explicit approval before modifying files or executing commands.
