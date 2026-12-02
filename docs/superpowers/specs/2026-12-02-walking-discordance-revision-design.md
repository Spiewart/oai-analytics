# Who says they walk but doesn't walk by steps: revision for the user's 2026-12-02 decisions

Revises `docs/superpowers/specs/2026-11-16-walking-discordance-design.md` (Part 4 of `analyses/walking_steps`). Everything in that spec stands unless this one changes it. In particular, its anti-goals on wording stand: no document implies that the "Yes, not a step walker" group misreports.

## Intent

Part 4 asks how the two "yes" groups differ. The user now wants it to ask **why the self-report and the device disagree**. The analysis tags each measure with the account of disagreement it bears on, and reads the results account by account. It also moves the device definition to the most lenient cadence, compares the two self-reports directly, and adds a model across everyone so that predictors of walking can be told apart from predictors of disagreement.

This stays exploratory, hypothesis-generating work. It is kept as its own analysis, with the option to fold it into the walking construct validity report later.

## Decided by the user (2026-12-02)

1. **Purpose:** assess the reasons for disagreement.
2. **Self-report anchor:** both the 96-month item and PASE walking, contrasted.
3. **Device cadence:** step walking bouts at **40 steps/min**, applied liberally. The population has or is at risk of knee OA, and 40 gives the most lenient device definition to report.
4. **Outcome:** both binary and continuous, **binary primary**.
5. **Population:** everyone, with a self-report × measure interaction. The user is open to argument here (see Approaches).
6. **Where it lives:** a separate analysis for now; folding it into the construct validity report stays possible.
7. **Status:** exploratory. No pre-registered decision rule.

Each goes in the ledger with `status = "confirmed"` and `source = "User's choice (2026-12-02)"`.

## Goals

1. **Step 0, check the 40 split.** Before any new comparison, read the `steps_40:bout_days` rows of `pro_accuracy.csv` for the 96-month item and PASE at 48 and 72 months. Report the size of each "yes" group at 40.
2. **Threshold movement.** Among self-reported walkers on the 96-month item, cross-tabulate group membership at 100 and at 40 steps/min. People who are "not a step walker" at 100 but are at 40 form a descriptive group, "Yes, walker at 40 only". Stage 1 shows them as an extra column.
3. **Stages 1 and 2 at 40.** Rerun the existing screen and trajectories with the new comparisons below.
4. **Stage 3, interaction screen (new).** For each measure, a model across everyone at the anchor, giving the measure's association with device walking among "yes" and among "no", and the ratio of the two.
5. **Continuous secondary (new).** Stage 3 again with minutes a day in step bouts at 40 (`step_bout40_min`, mean over valid waves) as the outcome.
6. **Account readout.** `DISCORDANCE.md` groups its leads by account (below) and sets the item and PASE results side by side.

## Non-goals

- No predictive model of disagreement (unchanged from the 2026-11-16 spec).
- No change to Parts 1 to 3, or to results already sent to collaborators.
- No new cadence definitions: 40, 60 and 100 are the ones already in `reference.step_cadences`.

## Approaches considered for the population (goal 4)

1. **"Yes" only (the current Part 4).** Answers "what is different about people whose yes is not borne out by the device". Easy to read and matches the positive predictive value already shown. It cannot tell whether a measure relates to disagreement or just to walking in general.
2. **Everyone, with self-report × measure.** A measure tied to device walking equally among "yes" and "no" is about walking. Only a difference between the two strata bears on disagreement. The cost is precision: the "no" stratum is small (314 people for the 96-month item), so interaction intervals will be wide.

**Chosen: 2 as the new stage 3, with the "yes" stratum's estimate shown beside each interaction.** That stratum estimate is the approach-1 answer from the same model, so both readings come from one fit. Stages 1 and 2 keep their "yes"-only design.

## Comparisons (`discordance.comparisons`)

| id | Self-report | Device definition | Device basis | Stages |
|---|---|---|---|---|
| `primary` | `item96` | `steps_40:bout_days` | mean of valid waves | 1, 2, 3 |
| `pase48` | `pase06_any` | `steps_40:bout_days` | 06 | 1, 2, 3 |
| `pase72` (new) | `pase08_any` | `steps_40:bout_days` | 08 | 1, 2, 3 |
| `item96_100` | `item96` | `steps_100:bout_days` | mean of valid waves | 1, 2, 3 |
| `pase48_100` | `pase06_any` | `steps_100:bout_days` | 06 | 1, 3 |
| `counts_mv` | `item96` | `counts_mv:bout_days` | mean of valid waves | 1, 3 |

`item96_100` and `pase48_100` are the former primary and replication. Keeping them lets the threshold's effect be read directly. Stage 2 runs on the first four only, to hold the model count near 150.

The pase72 comparison anchors stage 1's level window at 72 months and its change windows at 00–08 and 08–10. The builder adds `discordance.anchor_visit` per comparison.

## Accounts of disagreement

Each measure gets one account in a new ledger key, `discordance.accounts`. The wording below is neutral and goes into the outputs as written.

| Account | What it would mean | Measures (existing unless marked new) |
|---|---|---|
| Device week | Walking happened but the device week did not register it as a bout | 20-m pace, 400-m time, BMI, wear hours, valid days, weekend share, season; **new:** minutes a day at 1–39 steps/min, minutes a day at ≥40 steps/min outside bouts |
| Time frame | The item covers walking since age 50; the device covers one week years earlier | age, the item's amount answers (years, months, times) |
| Change | Walking changed between the device week and the answer | change 48 to 96 months in knee and health measures; knee replacement after the device week |
| Activity reported beyond walking | The person describes more activity on other self-reports too, relative to the device | PASE total minus walking and its component items; **new:** device total counts a day (not part of any step definition) |
| Context | Measures that bear on all accounts | sex, race, education, income, marital status, employment, subcohort, site, comorbidity, SF-12, CES-D, KL, WOMAC, KOOS sport |

Reading rule (descriptive): an account is "supported" for a comparison when at least one of its measures is a stage-1 lead (|SMD| ≥ 0.2) or has a stage-3 interaction whose 95% CI excludes 1. Results are reported for every account whether supported or not.

**The anchor contrast.** The time frame account should matter for the 96-month item and not for PASE, which asks about the past week near the device week. If time frame measures lead for `primary` but not for `pase48` or `pase72`, that supports the time frame account. The readout says this in one sentence per account.

## Stage 3: interaction screen

- **Sample:** everyone in the comparison, "yes" and "no".
- **Model, binary outcome:** device walker ~ self-report × measure + age at baseline + sex, a Poisson GLM with robust (sandwich) standard errors, giving risk ratios. Continuous measures are standardized to 1 SD of the comparison sample. Categorical measures use their merged levels from `discordance.category_groups`.
- **Measures:** the level at the anchor visit of every measure in stage 1, except steps a day and MV minutes, which define the groups.
- **Reported per measure:** the risk ratio among "yes" (95% CI), among "no" (95% CI), and their ratio (95% CI).
- **Continuous outcome:** a two-part model with the same terms. Part 1 is any minutes in step bouts at 40 (the same as `steps_40:any_bout`). Part 2 is log minutes a day among people with any, as a linear model. Reported as for the binary outcome, with part 2 as a ratio of geometric means.
- **No p-values and no Holm.** Stage 3 reports estimates and intervals only, and counts how many interaction intervals exclude 1 against the number expected by chance at 95%.
- **Small cells:** any stratum with fewer than `[egress] min_cell` people in an outcome level gets no estimate.

## Decided by Claude (the user can correct these)

- **Step 0 stop:** if the "Yes, not a step walker" group at 40 for the 96-month item has fewer than 150 people, the builder stops before stages 1 to 3 and reports the split to the user. With so few, the 40 definition leaves little to study.
- **The new device descriptors** (minutes at 1–39, minutes at ≥40 outside bouts, total counts a day) are averaged over the same valid waves that define the group. They are labelled "near the definition" in the readout, since they share minutes with it.
- **No "under 50 at the device week" measure.** OAI enrolled people aged 45 to 79, so almost no one is under 50 at the 48-month device week. Age itself carries the time frame account.
- **Stage 3 adjustment** matches stage 2 (`discordance.trend_covariates`: age at baseline, sex).

## Outputs (additions to `$OAI_RESULTS_DIR/walking_steps/<label>/`)

- `discordance_threshold.csv`: per self-report, counts of people by group at 100 and at 40.
- `discordance_interaction.csv`: per comparison, outcome (binary or continuous part), and measure, the stratum estimates and their ratio with 95% CIs, the account, and the people in each stratum.
- `DISCORDANCE.md`: the leads grouped by account, with the item and PASE side by side and one sentence per account on the anchor contrast.
- `discordance.pdf`: a forest plot of stage-3 interaction ratios by account, item and PASE side by side.

## Left to the builder

- Ledger entries for every item above, the README's Part 4 section, and tests on synthetic frames for stage 3 and the threshold table.
- Whether stage 3 runs in Python (statsmodels) or R beside stage 2.
- The per-comparison anchor key for pase72.
