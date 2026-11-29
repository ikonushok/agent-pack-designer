# Validation Evidence: Competition Track 0.7.0

Date: 2026-11-30. Scope: the conditional competition track added in v0.7.0.

## Changes Under Test

- `agent-pack-designer/references/competition-track.md` (new): track
  applicability signals, eleven generalized track rules with stop signals,
  the generated-pack contract, project-specific exclusions and limits.
- `SKILL.md` and `references/design-workflow.md`: track detection, competition
  primary replacing the generic primary, mature-project role revision rule.
- `scripts/validate_skill.py` and `scripts/validate_pack.py`: the new
  reference registered in both required-file lists.
- `tests/test_validate_pack_profiles.py`: two new regression tests.
- Starter-pack templates are untouched, so non-competition pack generation is
  unchanged.

## Commands Run And Results

| Command | Result |
|---|---|
| `python3 agent-pack-designer/scripts/validate_skill.py agent-pack-designer` | `RESULT: PASS L0` |
| `python3 agent-pack-designer/scripts/validate_pack.py --profile skill-designer-repository .` | `RESULT: PASS skill-designer-repository` |
| `python3 agent-pack-designer/scripts/validate_release_metadata.py .` | `RESULT: PASS release metadata` |
| `python -m unittest discover -s tests` | 49 tests: 48 passed, 2 symlink skips, 1 pre-existing failure |
| `git diff --check` | clean |
| Publication-language scan over `agent-pack-designer/`, `README.md`, `CHANGELOG.md`, `.github/` | no Cyrillic found |

The single test failure is `test_generated_pack_scans_claude_agent_files`,
a path-separator assumption that fails on Windows and was documented as a
known Windows issue in the v0.5.0 changelog. It fails identically on the
pre-change repository, so it is not a regression of this version; the Linux
CI run remains the platform of record.

Before/after comparison on the same repository: 47 tests, 1 failure, 2 skips
before the change; 49 tests, 1 failure, 2 skips after, with only the two new
tests added.

## L3 Exercise: Real Leaderboard Project

Applied the updated designer to `Avito_ML_cup_2026`, a real leaderboard-style
ranking competition project with a mature existing pack.

1. Track detection: competition signals were present (submission contract,
   public leaderboard, upload limit), so `references/competition-track.md`
   applied.
2. Audit path: `validate_pack.py --profile mature-existing-pack` initially
   returned FAIL with "missing identifiable primary workflow agent" and a
   warning that the competition role file lacked audit section signals.
3. Role decision: following the track's mature-project rule, no new role was
   created; the existing competition role was extended with the standard
   section contract (`Goal:`, `When to Use`, `Inspect First`, `Checklist`,
   `Stop Rules`, `Output`) without changing its content.
4. Re-audit after the role edit: `RESULT: PASS_WITH_RISKS EXISTING_PACK_AUDIT`.
   The only remaining warning is the absent `CLAUDE.md`, which is not a target
   for that project.
5. Router check: the generated-router row prescribed by the track already
   exists in the project router.

## Behavioral Scenario (L1)

- Competition project: the designer loads the competition reference, proposes
  a competition primary plus the validation reviewer, and adds the track
  router row without duplicating the generic primary.
- Non-competition project: the reference is not loaded and pack generation is
  unchanged; the materialized starter-pack check passes as before.

## Missing Evidence And Residual Risk

- One L3 project only; no second competition case has been exercised.
- L4 cross-project regression and L5 release readiness are not claimed.
- The mature-profile primary/reviewer heuristics rely on English markers and
  can misclassify non-English role files; this is recorded as a candidate
  improvement outside the 0.7.0 scope.
- The track reference does not promise leaderboard improvement; it changes
  the order and evidence standard of the work.
