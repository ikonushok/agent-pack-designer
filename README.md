# agent-pack-designer

Design minimal sufficient, validation-driven AI agent packs for Codex and Claude Code from project descriptions, README files, technical specs, or existing repository evidence.

`agent-pack-designer` is a portable Codex skill for creating or auditing project-specific agent packs that are intentionally scoped to the repository's real workflows, risks, and validation evidence. It designs the smallest role set that can handle the work responsibly: context routing, primary workflow ownership, risk or domain review, validation review, and optional trigger-only roles such as architecture, red-team, security, data quality, or release review when the project evidence justifies them.

It focuses on context economy, role separation, reviewer ownership, validation levels, and evidence boundaries, while avoiding speculative agents that add maintenance cost without improving reliability.

The skill also separates optional agent roles from optional project deliverables. Bonus, extra-credit, stretch, and checklist-only sections should not force a new agent, but they must remain visible in the generated workflow or reviewer output with an explicit status such as `implemented`, `not implemented`, `not claimed`, or `blocked`.

Specification discovery covers Spec Kit (`.specify/memory/constitution.md`, `specs/*/spec.md`) and ordinary specs under `spec/`, `specs/`, `docs/spec*`, `docs/requirements*`, `docs/design*`, or README sections. Missing, partial, or placeholder-only structured specs lead to relevant documentation fallback. The skill extracts deliverables, acceptance criteria, non-goals, constraints, and validation expectations with source references; claims above L2 require implementation checks and the evidence for the claimed level. See [Specification Discovery](agent-pack-designer/references/spec-discovery.md).

## Contents

New to agent packs or not comfortable with terminal setup? Start with [For Non-Technical Users](#for-non-technical-users).

- [How This Differs](#how-this-differs)
- [Operating Workflow](#operating-workflow)
- [Status](#status)
- [Codex And Claude Code Support](#codex-and-claude-code-support)
- [Install For Codex](#install-for-codex)
- [For Non-Technical Users](#for-non-technical-users)
- [Use With Claude Code](#use-with-claude-code)
- [Model And Permission Policy](#model-and-permission-policy)
- [Expected Output](#expected-output)
- [Validation Levels](#validation-levels)
- [Validate](#validate)
- [Example Audit Reports](#example-audit-reports)
- [Design Principles](#design-principles)
- [Language Policy](#language-policy)
- [Repository Layout](#repository-layout)
- [Release Notes](#release-notes)
- [License](#license)

It helps produce:

- [`AGENTS.md`](agent-pack-designer/assets/starter-pack/AGENTS.md) for Codex project rules.
- [`CLAUDE.md`](agent-pack-designer/assets/starter-pack/CLAUDE.md) for Claude Code project memory when Claude Code is in scope.
- [`agents/context_router.md`](agent-pack-designer/assets/starter-pack/agents/context_router.md) for choosing the minimum useful context.
- one primary project-specific workflow agent.
- one risk or domain reviewer only when a concrete recurring risk or review workflow justifies it.
- [`agents/validation_reviewer.md`](agent-pack-designer/assets/starter-pack/agents/validation_reviewer.md) for evidence and validation claims.
- [`agents/task_spec_short.md`](agent-pack-designer/assets/starter-pack/agents/task_spec_short.md) for non-trivial tasks.
- for leaderboard-style ML competitions, a competition primary workflow agent that replaces the generic primary (see [competition track](agent-pack-designer/references/competition-track.md)).
- optional extra agents only when current project evidence justifies them.

## How This Differs

`agent-pack-designer` is a design and audit skill, not a large agent marketplace or runtime synchronizer.

| Nearby project type | What it usually does | How `agent-pack-designer` differs |
|---|---|---|
| Config and pack synchronizers such as [`anywhere-agents`](https://github.com/yzhao062/anywhere-agents) | Keep shared rules, skills, hooks, and pack selections in sync across tools and repositories | Designs or audits the smallest project-specific pack from repository evidence before anything needs to be synchronized |
| Broad methodology frameworks such as [`superpowers`](https://github.com/obra/superpowers) | Provide an opinionated development workflow and reusable skills across many coding agents | Produces a minimal local pack with explicit routing, reviewer ownership, stop rules, and validation-level claims |
| Agent and skill marketplaces such as [`wshobson/agents`](https://github.com/wshobson/agents) | Publish ready-made agents, skills, commands, and plugins for multiple harnesses | Helps decide which agents should exist for one project, and rejects speculative roles that do not have current evidence |
| Migration skills such as [`migrate-to-codex`](https://github.com/openai/skills/blob/main/skills/.curated/migrate-to-codex/SKILL.md) | Convert existing Claude, skill, agent, hook, or MCP artifacts into Codex-compatible files | Focuses on pack design quality, token economy, role separation, and L0-L5 evidence boundaries rather than migration alone |

## Operating Workflow

Use `agent-pack-designer` in two main situations:

| Situation | Use this path | Expected result |
|---|---|---|
| You are starting from a project description, README, technical spec, or lightly documented repository | Create a new minimal pack | A small generated pack with one primary agent, validation ownership, optional reviewer when justified, and clear Codex/Claude support boundaries |
| Your project already has agents, reviewers, routing files, Claude files, or project memory | Audit the existing mature pack first | A read-only diagnosis of routing, role separation, validation claims, token economy, and the smallest justified update |

The safest first run for a new user is an audit or proposal before adding files:

    Use $agent-pack-designer to audit this project for a minimal Codex/Claude agent pack. Check current docs, routing needs, validation evidence, and agent count. Propose the smallest useful pack or update, but do not create files yet.

For a new minimal pack:

    Use $agent-pack-designer to design a minimal Codex/Claude agent pack for this project from README.md and the current repository. Keep it small, create only justified agents, and state validation level.

For an existing mature pack:

    Use $agent-pack-designer to audit the existing agent pack against the current repository. Check routing, role separation, validation claims, token economy, and Codex/Claude compatibility. If the pack is outdated, propose the smallest update: revise existing agents first, add new agents only when justified, and state validation level.

Run the audit again when the project materially changes, for example when:

- new subsystems or recurring workflows appear;
- validation commands, CI, deployment, or release gates change;
- documentation grows beyond the assumptions in the current agents;
- the project gains a new dominant risk, such as security, data quality, model leakage, reproducibility, API runtime, or release readiness;
- Codex or Claude Code support is added, removed, or made explicit.

The expected outcome is not always a new agent. Often the right update is a tighter [`agents/context_router.md`](agent-pack-designer/assets/starter-pack/agents/context_router.md), clearer validation ownership, renamed project-specific agents, or removal of speculative roles.

Use the default generated-pack shape for new packs. Use the `mature-existing-pack` profile when auditing a real project that already has its own agent layout:

    python3 agent-pack-designer/scripts/validate_pack.py --profile mature-existing-pack /path/to/project

For a customer-facing audit report:

    python3 agent-pack-designer/scripts/validate_pack.py --profile mature-existing-pack --report-md reports/customer/report.md /path/to/project

## Status

Version: 0.7.0

Current release `v0.7.0`: conditional competition track for leaderboard-style ML competitions, with the competition primary replacing the generic primary for such projects.

Changes and validation for v0.7.0 are recorded in [the changelog](CHANGELOG.md#v070---2026-11-30). Validation evidence and remaining checks are recorded in [the version report](reports/validation/competition-track-0.7.0-2026-11-30.md). Existing project packs are not automatically migrated; leaderboard outcomes, measurement quality and submission readiness require runtime evidence in the target project.

Historical evidence for earlier versions is recorded in [`reports/validation/`](reports/validation/):

- L1 sample prompt evidence.
- L2 generated-pack consistency evidence across three projects.
- L3 real-project simulation evidence for `hiking-route-recommender-demo`.
- L4-with-risks cross-project runtime regression evidence.
- L5 package release-readiness evidence.

Scope boundaries:

- Historical L5 evidence applies to the package version and release surface inspected in its report; it does not establish L5 for v0.6.0.
- [`validate_pack.py`](agent-pack-designer/scripts/validate_pack.py) with `--profile generated-pack` proves L2 structural consistency for a generated pack. It does not prove target-project runtime behavior.
- Runtime, production, deployment, model-quality, or project-specific claims require separate command output or recorded evidence.

## Codex And Claude Code Support

| Surface | Support model | What this repository provides |
|---|---|---|
| Codex | Installable skill | [`agent-pack-designer/SKILL.md`](agent-pack-designer/SKILL.md), [`agents/openai.yaml`](agent-pack-designer/agents/openai.yaml), [`references/`](agent-pack-designer/references/), [`assets/starter-pack/`](agent-pack-designer/assets/starter-pack/), and [`scripts/`](agent-pack-designer/scripts/) |
| Claude Code | Generated project files | Starter templates under [`assets/starter-pack/`](agent-pack-designer/assets/starter-pack/) that can be copied into a target project when Claude Code is an explicit target |
| Generated project packs | Cross-tool project guidance | Starter-pack [`AGENTS.md`](agent-pack-designer/assets/starter-pack/AGENTS.md) for Codex, optional starter-pack [`CLAUDE.md`](agent-pack-designer/assets/starter-pack/CLAUDE.md) for Claude Code, and shared [`agents/`](agent-pack-designer/assets/starter-pack/agents/) routing and reviewer files when the target project needs them |

Codex has the direct install path. Claude Code support is file-based: use or generate the starter-pack files for a target repository. Local workspace files such as root `AGENTS.md`, root `CLAUDE.md`, `.claude/`, `.codex/`, `.agents/`, and root `agents/` are intentionally ignored and are not part of the public package.

## Install For Codex

From the repository root:

    mkdir -p ~/.codex/skills
    cp -R agent-pack-designer ~/.codex/skills/agent-pack-designer

Restart Codex, then use:

    Use $agent-pack-designer to design a minimal agent pack for this project from its README.md and existing agent instructions if present.

The installable skill folder contains:

    agent-pack-designer/
      SKILL.md
      VERSION
      agents/openai.yaml
      references/
      assets/starter-pack/
      scripts/validate_skill.py
      scripts/validate_pack.py
      scripts/resolve_model_policy.py

## For Non-Technical Users

You do not need to browse the `assets/starter-pack/` folder or copy files by hand. Open your project in ChatGPT/Codex or Claude Code and ask the assistant to evaluate this repository first:

    Analyze this skill:
    https://github.com/ikonushok/agent-pack-designer

    Tell me whether adding an agent pack from it would be useful for this project.
    Check the project's real structure, docs, risks, and available validation.
    If README.md is missing, look for another project-context file.
    Do not create files yet.

If the assistant says the pack is useful, ask it to add the smallest project-specific pack:

    Add the recommended minimal agent pack from:
    https://github.com/ikonushok/agent-pack-designer

    Use the starter pack as a template, but adapt every file to my project.
    Put the generated files in the correct place for this project.
    Create only the agents that are justified by real recurring workflows or risks.
    If this project has no git, CI, tests, or runtime checks, do not claim L4 or L5.
    Before changing files, explain what you plan to create.
    After changing files, summarize what was added and what validation level is supported.

This usually means the assistant creates or updates files such as `AGENTS.md`, optional `CLAUDE.md`, and an `agents/` folder directly inside your project. For Claude Code, this is a project file setup rather than a global skill installation.

## Use With Claude Code

Claude Code can use:

1. [`assets/starter-pack/CLAUDE.md`](agent-pack-designer/assets/starter-pack/CLAUDE.md) as the project-memory template.
2. [`assets/starter-pack/agents/`](agent-pack-designer/assets/starter-pack/agents/) as the source for router, reviewer, and task-spec templates.

Example prompt:

    Use this repository to design a minimal Codex/Claude agent pack for my project. Keep the pack small and state validation level.

## Model And Permission Policy

Model assignment is optional. Generated packs default to permitted parent-model inheritance. When actual subagents are useful, define task profiles, user-approved candidates, reasoning requirements, permission intent and fallback in the existing project policy. Simple search and complex research can use different profiles without adding another role.

Concrete choices need current evidence for the actual product surface, sign-in method and account/workspace or API project. Use supported discovery tools exposed by that runtime; a plan name or public model catalog does not establish access. When discovery is unavailable, preserve permitted parent settings and state the limitation. Preserve explicit choices, budgets and quality requirements; new model listings do not automatically change the project.

The optional [offline resolver](agent-pack-designer/scripts/resolve_model_policy.py) evaluates supplied normalized policy/catalog JSON. It checks provenance context, freshness, approved candidates, allowlists and reasoning support, returning a proposal or `HOLD`/`BLOCK`. It does not authenticate or fetch catalogs, launch agents, install hooks or change settings. Discovery remains an instruction-driven workflow unless the target environment exposes a supported adapter. See [the input contract and example](agent-pack-designer/references/model-policy.md#optional-deterministic-resolver).

Generate native Claude Code or local Codex configuration only when that runtime is requested and its installed schema is supported. Model selection never expands rights. A read-only prompt or static configuration does not prove shell/MCP/external-service protection, and validation may legitimately need an allowed cache/output location. Hosted ChatGPT Work controls differ from local configuration. See [model and permission policy](agent-pack-designer/references/model-policy.md) for boundaries, official sources and behavioral acceptance.

## Expected Output

A generated project pack should normally contain:

    AGENTS.md
    CLAUDE.md
    agents/
      context_router.md
      primary_agent.md
      risk_reviewer.md          # only when a concrete risk or domain review workflow is justified
      validation_reviewer.md
      task_spec_short.md

Rename [`primary_agent.md`](agent-pack-designer/assets/starter-pack/agents/primary_agent.md) to a project-specific name when the target project has clear domain language. Include and rename [`risk_reviewer.md`](agent-pack-designer/assets/starter-pack/agents/risk_reviewer.md) only when a concrete recurring risk or domain review workflow is justified. When no specialized risk dominates, rely on `validation_reviewer.md` rather than adding a lightweight general reviewer.

## Validation Levels

| Level | What it proves | What it does not prove |
|---|---|---|
| L0 | Files, Markdown, YAML, naming, and obvious contradictions were statically checked | The pack works for a real task |
| L1 | One realistic prompt or task was tried and recorded | The pack is consistent across all routes or project types |
| L2 | Generated-pack routing, names, roles, stop rules, and templates are structurally consistent | Runtime behavior, production readiness, or mature-pack quality |
| L3 | The pack was applied to one real project case and the output was inspected | Cross-project robustness |
| L4 | Several materially different project cases were checked | Public release readiness or absence of residual risk |
| L5 | Release checks, red-team review, install verification, public docs, and residual risk were recorded | Runtime readiness of every target project using the pack |

Claim rules:

- Never claim runtime validation unless commands were actually run and inspected.
- Treat README and specs as intent, not proof of implementation.
- Treat tests, smoke checks, dry-runs, and command output as evidence.
- Do not treat [`validate_pack.py`](agent-pack-designer/scripts/validate_pack.py) success as L3, L4, or L5; the generated-pack profile proves L2 structural consistency only.
- Do not treat L2 as proof that every README/spec/checklist deliverable was semantically covered. Full deliverable coverage requires L3-style real-project evidence.

## Validate

Validate the skill scaffold:

    python3 agent-pack-designer/scripts/validate_skill.py agent-pack-designer

Expected result:

    RESULT: PASS L0

Validate a generated project pack. This remains the default profile for backward compatibility:

    python3 agent-pack-designer/scripts/validate_pack.py --profile generated-pack /path/to/generated-pack

Expected result for a structurally consistent generated pack:

    RESULT: PASS L2

Audit an existing mature project pack without requiring the generated starter-pack shape:

    python3 agent-pack-designer/scripts/validate_pack.py --profile mature-existing-pack /path/to/project

Validate a repository that owns an agent-pack design skill and intentional starter templates:

    python3 agent-pack-designer/scripts/validate_pack.py --profile skill-designer-repository /path/to/repository

Write a customer-facing Markdown audit report:

    python3 agent-pack-designer/scripts/validate_pack.py --profile mature-existing-pack --report-md reports/customer/report.md /path/to/project

`--audit-existing` remains a compatibility alias for `--profile mature-existing-pack`.
The mature profile checks routing, role separation, validation ownership, audit-section signals, and token economy; it does not claim generated-pack L2 consistency.
Profile mismatches return `NOT_APPLICABLE`; ambiguous targets return `INCONCLUSIVE`; read or processing failures return `TOOL_ERROR`.
The designer profile uses the installed validator implementation and does not execute validator code from the target repository.
Customer-facing audit reports are generated artifacts; keep them under the gitignored [`reports/customer/`](reports/customer/) folder unless a report must become formal validation evidence.

Higher validation levels require recorded trials:

- L1: one sample project prompt.
- L2: generated-pack consistency review.
- L3: one real project simulation.
- L4: cross-project regression.
- L5: public/release readiness review.

## Example Audit Reports

Example customer-facing audit reports live under [`reports/customer/`](reports/customer/).

They were generated with:

    python3 agent-pack-designer/scripts/validate_pack.py --profile mature-existing-pack --report-md reports/customer/<report-name>.md /path/to/project

These reports show the expected audit-report format for mature existing packs: routing, role separation, validation ownership, token economy, Codex/Claude compatibility, verdicts, and residual risks.

Customer reports are generated artifacts. They are examples and handoff outputs, not active agent-pack inputs. Keep new customer reports under the gitignored [`reports/customer/`](reports/customer/) folder unless a report must become formal validation evidence.

## Design Principles

- Minimal context first.
- One main agent, one validation path, and a reviewer only when a concrete risk or domain workflow justifies it.
- Project-specific agents stay inside the target project.
- Separate implementation, review, validation, and red-team responsibilities.
- Prefer revising existing agents before adding new ones.
- Do not add agents for hypothetical future tasks.
- Reuse existing code and keep durable knowledge in its maintained source; justify new files and standalone reports.
- Check integration and artifact consumers before completion or authorized archival; explain the next action and its purpose.

## Language Policy

Public/installable skill files are kept in English. Russian validation reports are acceptable during active development. For the current release-readiness pass, earlier Russian working reports were relocated under [`reports/validation/internal_ru/`](reports/validation/internal_ru/), while public docs and the current L5 report are English.

## Repository Layout

- [`agent-pack-designer/`](agent-pack-designer/)
  - [`SKILL.md`](agent-pack-designer/SKILL.md)
  - [`VERSION`](agent-pack-designer/VERSION) — installed package version
  - [`agents/openai.yaml`](agent-pack-designer/agents/openai.yaml)
  - [`references/`](agent-pack-designer/references/)
  - [`assets/starter-pack/`](agent-pack-designer/assets/starter-pack/)
  - [`scripts/validate_skill.py`](agent-pack-designer/scripts/validate_skill.py)
  - [`scripts/validate_pack.py`](agent-pack-designer/scripts/validate_pack.py)
  - [`scripts/resolve_model_policy.py`](agent-pack-designer/scripts/resolve_model_policy.py) — offline model-selection proposals
- [`CHANGELOG.md`](CHANGELOG.md)
- [`reports/validation/`](reports/validation/)
- [`README.md`](README.md)
- [`VERSION`](VERSION)
- [`LICENSE`](LICENSE)

## Release Notes

0.7.0 is tagged as the competition track update. See [the changelog](CHANGELOG.md#v070---2026-11-30) for the concrete changes and [validation evidence](reports/validation/competition-track-0.7.0-2026-11-30.md) for checks actually performed.

The update adds a conditionally applied competition track for leaderboard-style ML competitions and the guidance to detect it. For competition projects, the generated pack uses a competition primary agent instead of the generic primary, with task spec and validation checklist extensions scoped to the track. No new CLI, validation profile or unconditional role is added, non-competition pack generation is unchanged, and existing packs are not automatically migrated. It retains the model and permission contracts from 0.6.0 and the code, knowledge and artifact lifecycle contracts from 0.5.0.

Remaining post-0.3 work:

- Consider an installer only if manual copy becomes a recurring problem.

## License

MIT
