# UGREEN Hackathon 2026

## Project Goal

This repository is intended to:

- Research UGREEN Hackathon 2026.
- Analyze the official competition rules.
- Investigate the technical capabilities of UGREEN NAS, UGOS, and AI Skills.
- Research related AI agent, NAS, and edge AI hackathons.
- Develop candidate project ideas.
- Evaluate candidate ideas for user value, innovation, technical quality, and NAS integration.
- Leave the final competition project selection to the user.
- Begin development only after the final project idea is approved.

## Collaboration Model

```
User
→ ChatGPT
→ GitHub
→ Claude Code
→ GitHub
→ ChatGPT
→ User
```

- ChatGPT records research and development requirements as GitHub issues (or the user relays them).
- Claude Code executes the tasks, updates `docs/`, adds reports to `collaboration/cc-reports/`, and commits and pushes its changes.
- ChatGPT reviews the reports and documents on GitHub. Review feedback may be stored in `collaboration/chatgpt-reviews/`.
- The user makes decisions based on the reviews. Decisions are recorded in `docs/06_DECISION_LOG.md`.

## Authority

| Role | Responsibility |
|---|---|
| **User** | Final decision-making. |
| **ChatGPT** | Research planning, requirements analysis, research review, and proposing requirements for the next round. |
| **Claude Code** | Research, verification, technical analysis, implementation, testing, and GitHub updates. |
| **GitHub** | Single source of truth. |

## Repository Structure

```
README.md                 Project overview
CLAUDE.md                 Claude Code working rules (required reading)
docs/
  00_PROJECT_STATUS.md    Current progress
  01_COMPETITION_RULES.md Official rules
  02_RESEARCH_PLAN.md     Research backlog (R01–R06)
  03_TECHNICAL_FEASIBILITY.md
  04_COMPETITOR_ANALYSIS.md
  05_IDEA_EVALUATION.md
  06_DECISION_LOG.md      User decision log
research/                 Original research materials and notes
collaboration/
  cc-reports/             Structured Claude Code reports for each task
  chatgpt-reviews/        ChatGPT review feedback
  sessions/               Reserved for sanitized session records
skills/                   Skills (formal development after project approval)
tests/                    Testing and proof-of-concept validation
submissions/              Competition deliverables (used after project approval)
```

## Current Phase

**Phase 0: Project Collaboration Infrastructure Setup**

Codex tooling: [Session export](docs/CODEX_LOGGING_GUIDE.md), [Usage](docs/CODEX_USAGE_GUIDE.md), and [Context and collaboration](docs/CODEX_CONTEXT_GUIDE.md). Codex handles development and testing; Claude Code handles review and acceptance. The user retains final decision-making authority.

Task finalization: `./scripts/finalize.ps1 <TaskId> "<commit message>"`; see the [Finalize Workflow](docs/CODEX_FINALIZE_GUIDE.md). ChatGPT entry points: [PROJECT_STATUS](docs/00_PROJECT_STATUS.md), [Codex reports](collaboration/codex-reports/), and [Decision Log](docs/06_DECISION_LOG.md).

Finalization displays actual quota and token usage in the [Usage Footer](docs/CODEX_USAGE_GUIDE.md) and sends a [Windows notification and system sound](docs/CODEX_NOTIFICATION_GUIDE.md). Unverified quota values are displayed as UNKNOWN. No persistent process is required.

AUTO-001: [Bounded GitHub agent workflow](docs/AUTONOMOUS_DEVELOPMENT_GUIDE.md). Preview it with `python scripts/agent-orchestrator.py --dry-run`. Production tasks require authorization through the owner's plan. After Codex hands off a task, Claude review is required before it can be marked DONE.

Not yet started:

- Formal competition research
- Project idea selection
- Skill development
- Submission development
