# Competition Track

Apply this reference when designing or auditing an agent pack for a
leaderboard-style ML competition. Do not apply it to ordinary projects;
without the signals below, keep the pack generic.

## When This Track Applies

Treat the project as competition-track when most of these are present:

- a public leaderboard with a hidden private split;
- a submission artifact with a strict metric and format contract;
- a fixed deadline and limited submission budget;
- success measured by rank or score against other participants.

Typical sources: competition rules page, README metric/submission sections,
existing submission validators, archived participant solutions.

## Track Rules

These rules generalize lessons from real competition post-mortems. Numeric
examples from any single project are illustrations, not thresholds to copy.

### 1. Leader-first start

Before writing any plan, find and analyze 2-3 of the strongest available
solutions for this or a closely related task (writeups, repositories,
participant archives).

- Required deliverable: a hypothesis table — idea, expected signal, cost of
  own implementation, isolation method, stop criterion.
- A minimal reproduction track of a strong existing stack takes priority over
  developing a own stack from zero.
- Infrastructure correctness (metric, leakage guards, smoke runs) is an
  admission condition, not a winning path. Its budget is a day, not a week.
- Never present a generic "baseline → features → model → ensemble" outline as
  a competition strategy.

### 2. Data-day before the first model

Before any training, run a fixed set of EDA checks in one focused pass:

| Check | What it detects | What it feeds |
|---|---|---|
| Split A vs split B classifier | train vs val/test distribution shift | validation protocol that mimics test |
| Positional target bias | target dependence on candidate order | aux targets, debias, holdout design |
| Hidden train structure | subsets with a different generation mechanism | honest internal holdout from train |
| Leakage in both directions | features that predict the target too well; what a test row knows that a train row does not | feature availability contract |
| Feature staleness | age of statistics on val/test vs train | light feature variants, private-split protection |
| Single raw signal as baseline | each ready feature alone vs a trivial model | complexity floor |

Red flag: a model trained on train that scores below a single raw feature on
val is learning the shift, not the signal.

### 3. Model family follows the strongest raw signal

Identify the strongest raw signal of the task and choose the family that
consumes it directly:

| Strongest signal type | Primary family | GBDT role |
|---|---|---|
| Sequences/history, embeddings, sets | neural network with attention to that signal | probe, stacker, second blend member |
| Tabular statistics, counters | GBDT ranker | main track |

- Do not make GBDT the main track by default when the main signal requires
  manual packing into aggregates: every manual aggregate is lost information.
- A weak small neural placeholder is not evidence against neural approaches.

### 4. Full data from day 1, scale budget upfront

- Measure a learning curve (double the train data, record the delta) in the
  first week; it sets the expected gain of full data.
- A pipeline that does not scale to the full train set is a P0 blocker, not
  a background task.
- Compute and record what the current data slice costs in metric units.

### 5. Measurement discipline

| Rule | Implementation |
|---|---|
| Noise floor before comparisons | 10+ paired same-recipe runs with different seeds; paired per-group standard error; verify SE honesty |
| Minimum detectable effect | MDE computed and recorded before an experiment series |
| Pairing | all comparisons are paired per-group differences, not differences of means |
| Rule before run | acceptance/rejection criterion written down before the run; a threshold moved after triggering is logged as post-hoc |
| Holdout mimics test | checkpoint and member selection on data in test conditions, not on the same val used to read the effect |
| Judged at the ship level | a change is judged at the level it ships: member, pool, or file; a member-level effect can be zero at pool level |
| Every witness knows its blindness | for each evaluation split, list the features where it is fresher or staler than test; its veto on those features is disabled |

### 6. Domain shift is the main experiment

When domain shift is present — the train and test generation mechanisms
differ (order, time, popularity):

1. Build a detector of test-like objects inside train (classifier or
   statistical test).
2. Route them into a holdout and a training pool.
3. Add a small share (1-5%) of test-like objects to the final training phase
   (cooldown); tune the dose at the training length where it is applied.
4. Duplicate features that go stale toward test with light variants mixed at
   low weight.

### 7. Ensemble from day 1, distillation as a gated amplifier

- Build the pool immediately; a member from a different recipe is worth more
  than another seed of the same recipe.
- Measure diversity by error correlation, not by model count.
- When the pool is stably above its members and the target is noisy, distill
  the pool into students behind a measurable gate.
- "Simple blend later" is an anti-pattern: a second strong model does not
  appear by itself at the end of the project.

### 8. Free-gains preflight

Check before any expensive tuning:

- [ ] metric tie-breaking contract (pessimistic ties may need a higher-precision score head and a deterministic tie-break);
- [ ] object weight in the loss matches the weight in the metric;
- [ ] fields forbidden at inference are used as aux targets where allowed (input: no; target: yes);
- [ ] the metric is read correctly (full vs @K variants);
- [ ] a modern optimizer is considered.

### 9. Throughput is strategy

- Target iteration cost: a cheap screen with a known correction to the full
  run; expensive runs only after passing the gate.
- Budget: roughly 10 verified ideas per week; if the batch/step cost prevents
  that, optimize the iteration before running experiments.
- Every closed idea records its tested form (epochs, proxy, seeds); the
  closure covers only that form.
- A proxy test must have a positive control: a block with a known effect must
  pass through the proxy with the expected sign, otherwise the proxy may not
  close ideas.

### 10. Public leaderboard is a noisy measurement

- Before each submission, compute the paired public error between files; the
  board cannot distinguish files closer than its noise.
- Best-of-K near-duplicate submissions gain by selection; subtract that
  expectation from any reading.
- The submission limit is an information budget: try-files carry ideas with a
  positive local mean even if they did not pass the gate.
- Never select a recipe by public score; public is a rare external check of
  an already-made decision.

### 11. Closure discipline and journal

- Run manifest: command, git SHA, seed, slice fingerprint, feature set, wall
  time, peak RAM/VRAM, predictions path.
- The journal is the only memory; rebuild summaries from fresh records.
- Periodic audit: how many closed branches read positive? Compatible with
  50% noise means honest closures; significantly more means the rules are too
  strict.

### Track stop signals

Stop and revise the strategy when:

- the best model grows less than the noise floor for a week;
- three consecutive additions to the champion are non-positive (family
  exhausted; switch family, do not tune);
- more than 30% of decisions are made on differences below the MDE (fix the
  measurements first).

## Generated Pack Contract

For a competition-track project, generate a competition primary agent (for
example `agents/competition_strategy.md` or a project-specific name) that
**replaces** the generic primary agent instead of being added next to it.
The role file must keep the standard sections required by
`scripts/validate_pack.py`: `Goal:`, `When to Use`, `Inspect First`,
`Checklist`, `Stop Rules`, `Output`.

The competition primary checklist embeds the track rules as decisions with
evidence: leader-solution hypothesis table before planning, data-day before
first training, model family chosen from the strongest raw signal, scale
budget and learning curve, the measurement-discipline table, domain-shift
track, ensemble pool from day 1, free-gains preflight, throughput budget,
public-LB discipline, and the run manifest.

Add one router row to the generated `agents/context_router.md`:

- trigger: new competition project or no reproduced leader stack yet;
- primary: the competition primary agent;
- reviewer: the validation reviewer for the measurement protocol;
- validation: L0-L2 until the first reproduction evidence exists.

Extend the generated `agents/task_spec_short.md` only for competition-track
projects with these fields: scale budget and learning-curve status,
measurement protocol (noise floor, MDE, pre-registered acceptance rule),
data-day status, ensemble pool state, and submission budget.

Extend the generated validation reviewer checklist only for
competition-track claims: paired comparisons, pre-registered rule, test-like
holdout, ship-level judgment.

For mature projects, revise the existing primary role to absorb these duties;
do not create a competition role next to a role that already owns them.

## What Stays Project-Specific

Keep these in the generated project pack, never in this skill:

- concrete data fields, grouping keys, and split layouts;
- the exact metric and its reading conventions;
- numeric gains observed in any single project;
- framework-specific objective names, field names, or helper scripts;
- the content of archived participant solutions beyond the hypothesis-table
  method.

## Limits

- This reference does not promise leaderboard improvement; it changes the
  order and evidence standard of the work.
- Static validator success proves structure, not semantic coverage of these
  rules; exercise a realistic competition scenario before claiming the track
  works.
- Claims about measurement quality, leakage safety, or submission readiness
  still require the project pack's own validation levels L0-L5.
