# Changelog

## Unreleased

## v0.7.0 - 2026-11-30

- Add `references/competition-track.md`: a conditionally applied track for leaderboard-style ML competitions. It generalizes leader-first start, data-day EDA, model-family selection from the strongest raw signal, full-data scale budget, measurement discipline (noise floor, MDE, paired comparisons, pre-registered rules), domain shift as the main experiment, ensemble-from-day-1 with gated distillation, free-gains preflight, throughput strategy, public-leaderboard measurement discipline, and closure/journal audit, plus track stop signals and a generated-pack contract.
- Update `SKILL.md` and `references/design-workflow.md`: detect competition signals, replace the generic primary agent with the competition primary for such projects, extend task spec and validation checklists only for competition packs, and revise existing roles in mature projects instead of adding duplicate roles. Generic plans such as "baseline → features → model → ensemble" are rejected as competition strategies.
- Register the new reference in `scripts/validate_skill.py` and `scripts/validate_pack.py` required-file lists.
- Add regression tests covering the required reference and discoverability of the competition guidance. Non-competition pack generation is unchanged.

Validation: `python -m unittest discover -s tests` ran 49 tests on Windows/Python 3.12 with 48 passes, 2 symlink skips and 1 pre-existing path-separator failure documented since v0.5.0; use the Linux CI result for the repository's platform of record. `validate_skill.py`, the `skill-designer-repository` profile, release metadata, the publication-language scan and `git diff --check` also passed. One L3 exercise on a real leaderboard project is recorded in [the 0.7.0 evidence report](reports/validation/competition-track-0.7.0-2026-11-30.md). L4-L5 readiness is not claimed.

## v0.6.0 - 2026-10-12

- Add optional task profiles and model/permission contracts to existing roles, routing and task specs without adding agents. Inherit permitted parent settings when assignment or reliable discovery is unavailable.
- Discover choices through exposed authenticated runtime tools and match product surface, sign-in method and account/workspace or API project. Record source, observation time and project-selected freshness; do not infer access from plan names, saved configuration or public catalogs.
- Preserve explicit model/effort choices, user allowlists, budget and quality requirements. New model listings do not automatically become approved candidates. Refresh at boundary changes, expiry or access/quota failure; use bounded, previously approved fallback without assuming remaining quota or lower cost.
- Add `scripts/resolve_model_policy.py`, an offline JSON resolver for supplied account-scoped evidence. It checks freshness, scope, candidate order, allowlists, failed-model exclusions and reasoning support; returns selection/inheritance proposals or `HOLD`/`BLOCK`, always with runtime verification unclaimed. It does not fetch catalogs, read credentials, call providers or deploy configuration.
- Add `references/model-policy.md` with role contracts, input schema, synthetic example, current official sources and behavioral acceptance cases. Keep concrete model catalogs out of the portable skill.
- Separate model choice from read-only, scoped-write and validation-output permission intent. Generate native files only for explicitly targeted supported runtimes; explain Claude/local Codex/hosted differences, session overrides and shell/MCP enforcement limits.
- Require the shared policy and task evidence fields for newly generated packs while preserving the mature-existing profile for older layouts. Extend scaffold and regression checks.

Validation: see [the 0.6.0 evidence report](reports/validation/model-policy-0.6.0-2026-10-12.md). Offline selection tests and materialized-pack checks do not prove provider availability, quota, cost savings, model quality or runtime permission enforcement. L3-L5 readiness is not claimed.

## v0.5.0 - 2026-10-12

- Inspect existing implementations and callers before adding code; justify each new file and retained compatibility path.
- Keep durable cross-session decisions in one maintained source, link to it elsewhere, and distinguish current instructions from historical evidence.
- Treat a completion report as a chat response by default. Save separate reports when requested or needed for reproducibility, and preserve required experiment/preflight evidence in one evidence set.
- Distinguish live code, permanent inputs, generated outputs and frozen source snapshots. Before authorized archival, check consumers, running processes, provenance, old/new paths and byte preservation; do not archive by age alone.
- Check integration through entrypoints, imports, callers, CLI, configuration and documentation before completion; immediately explain the next concrete action and its purpose, distinguishing recommendations from authorized work.
- Centralize code/knowledge/artifact policy in starter `AGENTS.md`; update the seven existing Markdown templates without adding roles or automatically migrating existing project packs.
- Add task-spec fields for existing implementation/new files, knowledge destination, integration/artifact lifecycle, next step/purpose, and knowledge/integration results. Require them and the policy section for `generated-pack`, while retaining the flexible `mature-existing-pack` profile for older layouts.
- Add four behavioral acceptance scenarios to the quality rubric: ordinary verification without an unnecessary report, a durable decision in its canonical document, frozen experiment evidence, and cleanup with an active consumer.

Validation: `python -m unittest discover -s tests` passed all 31 tests on Linux/Python 3.11, matching the CI platform, with no skips. This includes rejection of each missing new completion field, rejection of a missing code/knowledge/artifact policy section, existing mature-layout compatibility, materialized starter consistency and trusted-validator isolation. Skill Creator `quick_validate.py`, `validate_skill.py`, the `skill-designer-repository` profile, release metadata, publication-language/link checks and `git diff --check` also passed.

The Windows/Python 3.12 suite had one failure and one error in existing tests (path separators and child-process output encoding), plus two symlink skips. No fixes to those platform assumptions were included; use the Linux result for the repository's CI platform. These checks establish L0 for the skill and L2 for materialized templates. Independent execution of the four behavioral scenarios and L3-L5 readiness for this version are not claimed.

## v0.4.0 - 2026-10-07

- Add specification discovery for Spec Kit files, ordinary specification directories, documentation, and README sections.
- Fall back to ordinary docs when structured specs are missing or placeholder-only, and supplement partially covered requirements.
- Extract deliverables, acceptance criteria, non-goals, constraints, and validation expectations with source provenance and explicit missing fields.
- Require code/test cross-checks and level-specific evidence before L3-L5 claims; report documentation/implementation conflicts without silently dropping requirements.
- Keep detailed discovery guidance in a reference linked from the skill and design workflow.
- Synchronize repository and installed package versions and allow release metadata checks for locally prepared, untagged versions.

Validation: L0 static validation and existing repository regression checks, recorded in `reports/validation/spec-discovery-0.4.0-2026-10-07.md`. No behavioral validation of the new discovery guidance or L3-L5 readiness is claimed.

## v0.3.1 - 2026-08-04

- Clarify that optional/future agents are different from optional, bonus, extra-credit, stretch, and checklist deliverables.
- Add deliverable coverage inventory guidance so generated packs keep bonus and optional sections visible through explicit status rather than silently dropping them.
- Update starter primary and reviewer templates to require explicit deliverable status.
- Clarify that L2 validation proves structural consistency, not semantic coverage of every README/spec/checklist deliverable.

Validation: L2 generated-pack consistency plus repository validation via `python3 -m unittest tests/test_validate_pack_profiles.py tests/test_validator_edge_cases.py`, `python3 agent-pack-designer/scripts/validate_skill.py agent-pack-designer`, and `python3 agent-pack-designer/scripts/validate_pack.py --profile skill-designer-repository .`.

## v0.3.0 - 2026-07-29

- Added explicit `generated-pack`, `mature-existing-pack`, and `skill-designer-repository` validation profiles.
- Kept `validate_pack.py --audit-existing` as a compatibility alias for the mature-existing profile.
- Added `--report-md` customer-facing Markdown report output for existing-pack audits, including what works, risks, recommended changes, and token-economy estimates.
- Added gitignored `reports/customer/` as the default location for generated customer-facing audit reports.
- Added internal MT5 research existing-pack audit evidence under `reports/validation/internal_ru/`.
- Added regression coverage for Claude agent discovery, intentional starter placeholders, report idempotence, profile mismatch, and verdict vocabulary.
- Added `NOT_APPLICABLE`, `INCONCLUSIVE`, and `TOOL_ERROR` terminal verdicts so target or tool failures are not reported as agent-quality failures.
- Made designer-profile validation use the installed trusted validator instead of executing target-owned Python.
- Recorded independent red-team review with blocking findings fixed before the final `PASS` verdict.
- Added a release metadata validation script and CI check for `VERSION`, README release wording, and tag consistency.
- Recorded v0.3.0 L5 release-readiness evidence for the current package surface.

Validation: L5 package release readiness via `reports/validation/l5-release-readiness-2026-07-29.md`.

## v0.2.0

- Added L1/partial-L2 validation evidence from comparing real project agent packs for hiking-route recommendation, loan-offer acceptance prediction, and credit-default prediction.
- Added real-project guidance for core, trigger-only, and optional/future agents, including `test_validation.md` as a validation reviewer alias and `CLAUDE.md` as optional unless Claude Code is targeted.
- Strengthened `scripts/validate_pack.py` for repeatable generated-pack L2 consistency validation across required sections, router references, agent roles, validation reviewer terms, unresolved template tokens, and validation-level claims.
- Added an L2 candidate report from a materialized generated pack for `credit-default-prediction`.
- Added cross-project generated-pack L2 validation evidence for `credit-default-prediction`, `loan-offer-acceptance-prediction`, and `hiking-route-recommender-demo`.
- Added L3 real-project simulation evidence for `hiking-route-recommender-demo` using a generated pack in `/private/tmp`.
- Added L4-with-risks runtime regression evidence across generated-pack-guided simulations for `go_through_the_forest`, `credit-default-prediction`, and `loan-offer-acceptance-prediction`, with target repositories left unchanged.
- Added L5 package release-readiness evidence, including language/publication pass, clean install verification, generated-pack smoke validation, and red-team claim audit.
- Relocated Russian working validation reports under `reports/validation/internal_ru/` for publication hygiene while keeping public docs and the L5 report in English.
- Documented language policy: public/installable files stay English, while Russian working validation reports require a language/publication pass before international release.

Validation: L5 package release readiness via `reports/validation/l5-release-readiness-2026-07-27.md`.

## v0.1.0

Initial installable release candidate.

- Added Codex skill metadata in `agent-pack-designer/agents/openai.yaml`.
- Strengthened `SKILL.md` with minimal-pack workflow, stop rules, and validation evidence reporting.
- Expanded starter-pack templates for `AGENTS.md`, `CLAUDE.md`, routing, primary workflow, risk review, task specs, and validation review.
- Added reference guidance for design workflow, agent quality, and validation levels.
- Added `agent-pack-designer/scripts/validate_skill.py` for L0 static scaffold validation.

Validation: L0 via `python3 agent-pack-designer/scripts/validate_skill.py agent-pack-designer`.
