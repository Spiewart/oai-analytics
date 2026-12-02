# Walking Discordance Revision Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. Do the tasks in order. Each task ends with a commit. Do not skip a "watch it fail" step.

**Goal:** revise Part 4 of `analyses/walking_steps` (the discordance analysis) for the user's 2026-12-02 decisions:
- 40 steps/min is the primary device rule;
- PASE at 72 months is added;
- a new stage 3 fits an interaction model across everyone;
- a continuous secondary outcome is added;
- the readout is grouped by account of disagreement.

**Spec:** `docs/superpowers/specs/2026-12-02-walking-discordance-revision-design.md`. It revises `docs/superpowers/specs/2026-11-16-walking-discordance-design.md`. Read both before Task 1. The earlier plan, `docs/superpowers/plans/2026-11-16-walking-discordance.md`, shows how the current code was built.

**Architecture (what changes):**
- **`src/oai/derive/devices.py`:** `person_wave` can count wear minutes at extra cadence cut-points (here 1 step/min, giving "minutes with any steps").
- **`discordance.py`** gains these pure functions:
  - per-comparison windows;
  - the "walker at 40 only" group and the threshold table;
  - robust Poisson and linear models in numpy;
  - the stage-3 interaction screen;
  - accounts of disagreement;
  - new markdown sections.
- **`discordance_frame.py`** writes one more frame, `discordance_outcomes.parquet` (device walker status and bout minutes for everyone, including "No"). It also writes `discordance_threshold.csv` and applies the stop rule.
- **`discordance_screen.py`** uses each comparison's own anchor and windows, and adds the "walker at 40 only" summary column.
- **New step `discordance_interaction.py`** (stage 3, Python + numpy) writes `discordance_interaction.csv`.
- **`discordance_trends.R`** fits only the comparisons in `discordance.trend_comparisons`.
- **`discordance_holm.py`** (still the only writer of `DISCORDANCE.md`) adds the stage-3 and account sections.
- **`discordance.qmd`** gets the new comparisons, windows, threshold table and a stage-3 forest plot.

**Tech stack:** Python (polars, numpy, pytest), with no new Python dependency: stage 3 is written in numpy because statsmodels is not installed. The rest is R (`oaimodels`), Quarto/typst, and the `oai` ledger and CLI.

## Global Constraints

Read these before every task.

- **Branch:** work on `claude/walking-discordance-revision`, created from an up-to-date `main`. Push it and open a draft PR at the end (Task 10).
- **Group labels stay exactly** `"Yes, step walker"`, `"Yes, not a step walker"`, `"No"` (`discordance.GROUPS`). The extra descriptive group is labelled exactly `"Yes, walker at 40 only"`.
- **Comparisons**, in this order (the ledger's order is the output order):

  | id | self-report | device definition | basis | stage 2 |
  |---|---|---|---|---|
  | `primary` | `item96` | `steps_40:bout_days` | `mean` | yes |
  | `pase48` | `pase06_any` | `steps_40:bout_days` | `06` | yes |
  | `pase72` | `pase08_any` | `steps_40:bout_days` | `08` | yes |
  | `item96_100` | `item96` | `steps_100:bout_days` | `mean` | yes |
  | `pase48_100` | `pase06_any` | `steps_100:bout_days` | `06` | no |
  | `counts_mv` | `item96` | `counts_mv:bout_days` | `mean` | no |

- **Known sizes (default label):**
  - `item96_100` must still give 341 / 910 / 314 (step walker / not / No), n = 1,565.
  - Every `item96` comparison has the same 1,565 people and 314 "No".
  - Under the default label, the frame step raises if either check fails.
- **Stop rule:** if `primary`'s "Yes, not a step walker" has fewer than `discordance.min_not_walker` (150) people, `discordance_frame.py` raises `SystemExit` with the group sizes. If that happens on real data, stop the plan and report the sizes to the user. Do not lower the number yourself.
- **Wording:**
  - Results text (markdown, report, CSV notes) never uses "bias", "over-report", "overreport", "false positive", "correction", "misclassif" or "misreport".
  - Name the fourth account exactly "Activity reported beyond walking".
- **Results contain aggregates only:**
  - Person-level frames go to `OAI_FRAME_DIR`.
  - Count columns are named `persons_*`.
  - Every count of 1..`[egress] min_cell − 1` people is nulled, and any estimate resting on such a cell is nulled.
  - `uv run oai check-egress <results dir>` must report 0 problems.
- **No p-values and no Holm in stage 3.** Report estimates and 95% CIs only.
- **No collaborator names** in committed files.
- **Commits:** use conventional messages (`feat(walking_steps): ...`). Every commit message ends with `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.
- **Fast checks before every commit:**

  ```bash
  uv run pytest tests/test_walking_steps.py tests/test_derive_devices.py tests/test_assumptions_ledgers.py -q
  uv run ruff check . && uv run ruff format --check .
  ```

- **Real data** is needed only in Task 0 and Task 9. Every other task must pass on synthetic tests alone.

## Review Focus

These are the places a careless build goes wrong. Each has a named test.

1. **A comparison with its own anchor.** `pase72` uses level `08` and windows `00→08`, `08→10`. All others use `06`, `00→06`, `06→10` (Task 4, `test_tv_values_uses_comparison_anchor`).
2. **The interaction model's three numbers.** With a binary measure and no covariates, the stratum risk ratios must equal the raw ratios of proportions exactly, and their ratio must equal the interaction (Task 5, `test_interaction_effects_matches_two_by_two`).
3. **The robust SE.** For a saturated 2×2, the sandwich SE of the log RR equals the delta-method SE (Task 5, `test_robust_poisson_se_matches_delta_method`).
4. **Small cells in stage 3.** An outcome level or a binary-measure level with 1..min_cell−1 people in a stratum gets no estimate and a note (Task 5, `test_interaction_effects_small_cell`).
5. **A measure that is also a covariate** (`age0`, `sex`). It must not appear twice in the design (Task 6, `test_stage3_drops_covariate_equal_to_measure`).
6. **Every measure has exactly one account,** and post-anchor change windows in knee and health measures count as "Change" (Task 7, `test_every_measure_has_one_account`, `test_account_of_change_window`).
7. **Neutral wording** in all new markdown (Task 7, extend `test_discordance_text_is_neutral`).

---

### Task 0: Check the 40 steps/min split on real data (no code)

The spec's Step 0. It decides whether the rest of the plan runs.

- [ ] **Step 1: Run the current pipeline's `pro_validity` step if its results are missing.** Run: `ls ~/oai-work/results/walking_steps/default/pro_accuracy.csv || uv run oai run walking_steps`.
- [ ] **Step 2: Read the 40 steps/min rows.**

```bash
uv run python - <<'EOF'
import polars as pl
acc = pl.read_csv("~/oai-work/results/walking_steps/default/pro_accuracy.csv".replace("~", __import__("os").path.expanduser("~")))
print(acc.filter(pl.col("definition").is_in(["steps_40:bout_days", "steps_100:bout_days"])
                 & pl.col("pro").is_in(["item96", "pase06_any", "pase08_any"]))
      .select("pro", "device", "definition", "n", "tp", "fp", "fn", "tn"))
EOF
```

How to read it:
- `tp` = "Yes, step walker", `fp` = "Yes, not a step walker", `fn + tn` = "No".
- For `item96` with device "mean of valid waves", the `steps_100` row must read tp 341, fp 910, fn + tn 314.

- [ ] **Step 3: Decide.**
  - If `fp` for `item96`, `steps_40:bout_days`, "mean of valid waves" is **below 150**, stop. Report the four numbers for each self-report to the user, then wait.
  - Otherwise write the numbers into the PR description draft (Task 10) and go on.

### Task 1: Ledger

**Files:**
- Modify: `analyses/walking_steps/assumptions.toml`
- Regenerate: `analyses/walking_steps/ASSUMPTIONS.md`
- Test: `tests/test_walking_steps.py`

- [ ] **Step 1: Write the failing test** (append to `tests/test_walking_steps.py`):

```python
import tomllib  # put with the other imports at the top


def _ledger() -> dict:
    return tomllib.loads((ANALYSIS_DIR / "assumptions.toml").read_text())


def test_discordance_revision_ledger():
    L = _ledger()
    comps = L["discordance"]["comparisons"]["value"]
    assert list(comps) == ["primary", "pase48", "pase72", "item96_100", "pase48_100", "counts_mv"]
    assert comps["primary"] == ["item96", "steps_40:bout_days", "mean"]
    assert comps["pase72"] == ["pase08_any", "steps_40:bout_days", "08"]
    assert L["discordance"]["trend_comparisons"]["value"] == ["primary", "pase48", "pase72", "item96_100"]
    assert L["discordance"]["comparison_windows"]["value"]["pase72"] == {
        "anchor": "08", "change": [["00", "08"], ["08", "10"]]
    }
    for key in ("purpose", "anchor_contrast", "stage3_population", "stage3_outcomes", "home", "status"):
        assert L["discordance"][key]["status"] == "confirmed", key
```

`ANALYSIS_DIR` already exists in the test file; check its name with `grep -n ANALYSIS_DIR tests/test_walking_steps.py`. If the ledger is nested differently, the TOML key `[discordance.comparisons]` parses as `L["discordance"]["comparisons"]`.

- [ ] **Step 2: Watch it fail.** Run: `uv run pytest tests/test_walking_steps.py -k revision_ledger -q`.
- [ ] **Step 3: Edit the ledger.**

Replace the `[discordance.comparisons]` entry with:

```toml
[discordance.comparisons]
value = { primary = ["item96", "steps_40:bout_days", "mean"], pase48 = ["pase06_any", "steps_40:bout_days", "06"], pase72 = ["pase08_any", "steps_40:bout_days", "08"], item96_100 = ["item96", "steps_100:bout_days", "mean"], pase48_100 = ["pase06_any", "steps_100:bout_days", "06"], counts_mv = ["item96", "counts_mv:bout_days", "mean"] }
status = "confirmed"
source = "User's choice (2026-12-02): step bouts at 40 steps/min applied liberally, the most lenient device definition for people with or at risk of knee OA; both the 96-month item and PASE walking, contrasted. The 100 steps/min and counts_mv rows keep the 2026-11-16 comparisons so the threshold's effect can be read directly (Claude's choice)."
rationale = "Each is (self-report id, device walker definition, device basis). The first is primary."
```

Add these entries after `[discordance.category_groups]`:

```toml
[discordance.purpose]
value = "reasons_for_disagreement"
status = "confirmed"
source = "User's choice (2026-12-02): assess the reasons the self-report and the device disagree"

[discordance.anchor_contrast]
value = ["item96", "pase"]
status = "confirmed"
source = "User's choice (2026-12-02): both self-reports, contrasted"

[discordance.stage3_population]
value = "everyone_interaction"
status = "confirmed"
source = "User's choice (2026-12-02): everyone, with a self-report x measure interaction (the user is open to argument); the 'yes' stratum estimate is shown beside each interaction (Claude's choice, spec 2026-12-02)"
choices = ["everyone_interaction"]

[discordance.stage3_outcomes]
value = ["binary", "continuous"]
status = "confirmed"
source = "User's choice (2026-12-02): both, binary primary"

[discordance.home]
value = "separate"
status = "confirmed"
source = "User's choice (2026-12-02): a separate analysis for now, may fold into the construct validity report later"

[discordance.status]
value = "exploratory"
status = "confirmed"
source = "User's choice (2026-12-02): exploratory, hypothesis-generating; no pre-registered decision rule"

[discordance.trend_comparisons]
value = ["primary", "pase48", "pase72", "item96_100"]
status = "assumed"
source = "Claude's choice (spec 2026-12-02): stage 2 runs on the first four comparisons only, to hold the model count near 150"

[discordance.comparison_windows]
value = { pase72 = { anchor = "08", change = [["00", "08"], ["08", "10"]] } }
status = "assumed"
source = "Claude's choice (spec 2026-12-02): the 72-month PASE comparison is anchored at its own visit; comparisons not listed use discordance.anchor_visit and discordance.change_windows"

[discordance.threshold_pairs]
value = { primary = "item96_100", pase48 = "pase48_100" }
status = "assumed"
source = "Claude's choice (spec 2026-12-02): each 40 steps/min comparison and its 100 steps/min twin; 'Yes, walker at 40 only' is the twin's 'Yes, not a step walker' who are this comparison's 'Yes, step walker'"

[discordance.min_not_walker]
value = 150
status = "assumed"
source = "Claude's choice (spec 2026-12-02): below this many 'Yes, not a step walker' at 40 steps/min for the 96-month item, the build stops and the split goes to the user"

[discordance.descriptor_cadence]
value = 40
status = "confirmed"
source = "User's choice (2026-12-02) of 40 steps/min: the device-week descriptors 'minutes at 1 to 39 steps/min' and 'minutes at 40+ steps/min outside bouts' use it"

[discordance.any_step_cadence]
value = 1
status = "assumed"
source = "Claude's choice (spec 2026-12-02): a wear minute with at least this many steps counts as a minute with any steps, for minutes at 1 to 39 steps/min"

[discordance.stage3_family]
value = "poisson_robust"
status = "assumed"
source = "Claude's choice (spec 2026-12-02): Poisson GLM with log link and sandwich (HC0) standard errors, giving risk ratios (Zou 2004), written in numpy; the continuous outcome is a two-part model (any bout minutes: the same Poisson; log minutes among those with any: linear model with sandwich SEs, reported as a ratio of geometric means)"
choices = ["poisson_robust"]

[discordance.stage3_minutes]
value = { counts_mv = "purposeful_min", steps = "step_bout{c}_min" }
status = "assumed"
source = "Claude's choice (plan 2026-12-02): the continuous outcome is the bout minutes a day of the comparison's own device family (step_bout40_min for the 40 steps/min comparisons, as the spec names; step_bout100_min and purposeful_min for the others)"

[discordance.change_areas]
value = ["knee", "health"]
status = "assumed"
source = "Claude's choice (spec 2026-12-02): a change window that starts at the comparison's anchor, in a measure of these areas, belongs to the 'Change' account"

[discordance.accounts]
value = { device_week = ["pace_20m", "walk_400m_time", "bmi", "wear_hr", "valid_days", "weekend_share", "season", "slow_step_min", "unbouted_step_min"], time_frame = ["age", "amount_years", "amount_months", "amount_times"], change = ["replaced_any"], beyond_walking = ["total_minus_walking", "light_sport", "moderate_sport", "strenuous_sport", "muscle", "light_housework", "heavy_housework", "home_repairs", "yard", "garden", "caring", "work_active", "counts_per_day"], context = ["age0", "sex", "race", "education", "income", "married", "employed", "subcohort", "site", "comorbidity", "sf12_physical", "sf12_mental", "cesd", "kl_worse", "womac_pain", "womac_function", "womac_walk", "frequent_pain_any", "koos_sport", "total", "walking_any", "hours_5plus", "sitting_long", "steps", "mv_min"] }
status = "assumed"
source = "Claude's choice (spec 2026-12-02): the account of disagreement each measure bears on. Device week: walking happened but the week did not register it as a bout. Time frame: the item covers walking since age 50, the device one week years earlier. Change: walking changed between the device week and the answer (plus post-anchor change windows of discordance.change_areas). Activity reported beyond walking: the person describes more activity on other self-reports too, relative to the device. Context: bears on all accounts"
```

Then regenerate the readable ledger: `uv run oai assumptions walking_steps --write`.

- [ ] **Step 4: Watch it pass.** Run the fast checks. `tests/test_assumptions_ledgers.py` must pass too. If it rejects a field such as `choices`, copy the shape of a neighbouring entry that it accepts.
- [ ] **Step 5: Commit.** Message: `feat(walking_steps): ledger for the 2026-12-02 discordance revision`.

### Task 2: Device descriptors (minutes with any steps, unbouted minutes, total counts)

**Files:**
- Modify: `src/oai/derive/devices.py` (`person_wave`)
- Modify: `analyses/walking_steps/persons.py`
- Modify: `analyses/walking_steps/discordance.py` (`DEVICE_NUMBERS`, `device_descriptors`, `MEASURES`, `NEAR_DEFINITION`)
- Modify: `analyses/walking_steps/discordance_frame.py` (the `device_descriptors` call)
- Test: `tests/test_derive_devices.py`, `tests/test_walking_steps.py`

**Interfaces:**
- `person_wave(minutes, rules, cadences, min_step_days, extra_cutpoints: Sequence[int] = ())`. The extra cut-points are passed only to `StepRules(cadence_cutpoints=...)`, so `cadence{c}_min` also appears for each extra `c`. Step bouts are still computed for `cadences` only. With the default `()`, behaviour is unchanged.
- `device_descriptors(device, calendar, key, cadence: int = 40, any_cadence: int = 1)` returns, per person over the basis's valid waves:
  - `valid_days, wear_hr, steps, mv_min, counts_per_day`;
  - `slow_step_min` = mean of (`cadence{any}_min` − `cadence{cadence}_min`): minutes a day at 1–39 steps/min;
  - `unbouted_step_min` = mean of max(`cadence{cadence}_min` − `step_bout{cadence}_min`, 0): minutes a day at 40+ steps/min outside bouts;
  - `season, weekend_share` as before.

  Each difference is computed per wave, then averaged over waves.
- New `MEASURES` entries, all `("device", "continuous", source)`:
  - `"counts_per_day"`: "oai.derive.devices.person_wave counts_per_day (all activity counts, not part of any step definition)";
  - `"slow_step_min"`: "cadence1_min − cadence40_min";
  - `"unbouted_step_min"`: "cadence40_min − step_bout40_min, floored at 0".
- `NEAR_DEFINITION = ("slow_step_min", "unbouted_step_min", "counts_per_day")`. These share minutes with the device definitions, so the readout labels them "(near the definition)".

- [ ] **Step 1: Write the failing tests**

In `tests/test_derive_devices.py`, find the existing `person_wave` test and its minutes fixture (`grep -n "person_wave" tests/test_derive_devices.py`). Add a test that calls it twice on the same fixture:

```python
def test_person_wave_extra_cutpoint_adds_column_only():
    base = person_wave(MINUTES, RULES, [40], MIN_STEP_DAYS)          # use the fixture names the file already has
    extra = person_wave(MINUTES, RULES, [40], MIN_STEP_DAYS, extra_cutpoints=(1,))
    assert "cadence1_min" in extra.columns and "cadence1_min" not in base.columns
    assert "step_bout1_min" not in extra.columns
    both = extra.drop_nulls("cadence1_min")
    assert (both["cadence1_min"] >= both["cadence40_min"]).all()
    assert base.drop("cadence1_min", strict=False).equals(extra.drop("cadence1_min").select(base.columns))
```

If the file has no reusable fixture, build a tiny minutes frame the way its existing `person_wave` test does, and copy that construction.

In `tests/test_walking_steps.py`, extend `test_device_descriptors_mean_basis_averages_valid_waves`. Add these columns to its `device` frame:

```python
            "counts_per_day": [300000.0, 200000.0, 100000.0],
            "cadence1_min": [200.0, 100.0, 50.0],
            "cadence40_min": [60.0, 40.0, 10.0],
            "step_bout40_min": [20.0, 50.0, 0.0],
```

Then add these asserts:

```python
    assert r["counts_per_day"] == 250000.0
    assert r["slow_step_min"] == pytest.approx(((200 - 60) + (100 - 40)) / 2)   # 100
    assert r["unbouted_step_min"] == pytest.approx(((60 - 20) + 0) / 2)        # 40 - 50 floored at 0
```

- [ ] **Step 2: Watch them fail.** Run: `uv run pytest tests/test_derive_devices.py tests/test_walking_steps.py -k "extra_cutpoint or device_descriptors" -q`.
- [ ] **Step 3: Implement.**
  - **`person_wave`:** `step_rules = StepRules(cadence_cutpoints=tuple(cadences) + tuple(c for c in extra_cutpoints if c not in cadences))`. The `step_cols` filter already keeps every `cadence*` column.
  - **`persons.py`:** pass `extra_cutpoints=(int(A["discordance.any_step_cadence"]),)`.
  - **`device_descriptors`:** select the new raw columns, cast them to Float64, and compute the two differences per row with `pl.max_horizontal(..., 0)` for the floor. Then aggregate as now, averaging every number over the valid waves. Keep `season` as the earliest valid wave's value.
  - **`discordance_frame.py`:** call `d.device_descriptors(device, calendar, key, int(A["discordance.descriptor_cadence"]), int(A["discordance.any_step_cadence"]))`.
- [ ] **Step 4: Watch them pass.** Run the fast checks.
- [ ] **Step 5: Commit.** Message: `feat(walking_steps): device-week descriptors near the 40 steps/min definition`.

### Task 3: Outcomes frame, stop rule and threshold table

**Files:**
- Modify: `analyses/walking_steps/discordance.py`
- Modify: `analyses/walking_steps/discordance_frame.py`
- Test: `tests/test_walking_steps.py`

**Interfaces:**
- `ONLY_LOW = "Yes, walker at 40 only"`
- `family_minutes(definition: str, mapping: dict[str, str]) -> str`:
  - `"counts_mv:bout_days"` gives `mapping["counts_mv"]` (`purposeful_min`);
  - `"steps_40:bout_days"` gives `mapping["steps"].format(c=40)` (`step_bout40_min`);
  - anything else raises `ValueError`.
- `outcomes(answers: pl.DataFrame, walkers: pl.DataFrame, definition: str, minutes: str) -> pl.DataFrame[ID, yes, walker, minutes]`. Same people as `assign_groups` (inner join on ID). `walker` is the Boolean definition column; `minutes` is Float64.
- `only_low(groups: pl.DataFrame, comparison: str, twin: str) -> pl.DataFrame[ID]`: IDs that are "Yes, step walker" in `comparison` and "Yes, not a step walker" in `twin`.
- `threshold_table(groups: pl.DataFrame, pairs: dict[str, str], min_cell: int) -> pl.DataFrame[comparison, twin, group_twin, group_this, persons]`:
  - one row for every pair of group labels present (cross-tab of each person's group in the twin and in this comparison);
  - `persons` is nulled when it is 1..min_cell−1.

- [ ] **Step 1: Write the failing tests**

```python
def test_family_minutes():
    m = {"counts_mv": "purposeful_min", "steps": "step_bout{c}_min"}
    assert d.family_minutes("steps_40:bout_days", m) == "step_bout40_min"
    assert d.family_minutes("counts_mv:bout_days", m) == "purposeful_min"
    with pytest.raises(ValueError):
        d.family_minutes("odd:bout_days", m)


def test_outcomes_keeps_everyone_with_both():
    answers = pl.DataFrame({"ID": [1, 2, 3, 4], "yes": [True, True, False, True]})
    walkers = pl.DataFrame({"ID": [1, 2, 3], "steps_40:bout_days": [True, False, True],
                            "step_bout40_min": [30.0, 0.0, 12.0]})
    o = d.outcomes(answers, walkers, "steps_40:bout_days", "step_bout40_min").sort("ID")
    assert o["ID"].to_list() == [1, 2, 3]
    assert o["walker"].to_list() == [True, False, True]
    assert o["yes"].to_list() == [True, True, False]
    assert o["minutes"].to_list() == [30.0, 0.0, 12.0]


def _groups_pair():
    S, N, NO = d.GROUPS
    return pl.DataFrame({
        "comparison": ["primary"] * 4 + ["item96_100"] * 4,
        "ID": [1, 2, 3, 4] * 2,
        "group": [S, S, N, NO, S, N, N, NO],
    })


def test_only_low_and_threshold_table():
    g = _groups_pair()
    assert d.only_low(g, "primary", "item96_100")["ID"].to_list() == [2]
    t = d.threshold_table(g, {"primary": "item96_100"}, min_cell=1)
    row = t.filter((pl.col("group_twin") == d.GROUPS[1]) & (pl.col("group_this") == d.GROUPS[0]))
    assert row["persons"].item() == 1
    assert t["persons"].sum() == 4
    masked = d.threshold_table(g, {"primary": "item96_100"}, min_cell=2)
    assert masked["persons"].null_count() == masked.height  # every cell here holds 1 person
```

- [ ] **Step 2: Watch them fail.** Run: `uv run pytest tests/test_walking_steps.py -k "family_minutes or outcomes or only_low" -q`.
- [ ] **Step 3: Implement the four functions in `discordance.py`. Then wire `discordance_frame.py`:**
  1. **Group checks:** replace the size check on `primary` with these two:
     - `item96_100` must equal `{341, 910, 314}` under the default label;
     - for every comparison whose self-report is `item96`, the "No" size is 314 and the total is 1,565 under the default label.

     Keep the `ValueError` style.
  2. **Stop rule:** right after printing `sizes`, if `primary`'s "Yes, not a step walker" is below `A["discordance.min_not_walker"]`, raise `SystemExit(f"stop: 'Yes, not a step walker' at 40 steps/min = {n} < {min}; sizes: {primary}")`. This applies under every label.
  3. **Outcomes frame:** for each comparison, `outcomes(pros[pro_id][2], waves[key], definition, family_minutes(definition, A["discordance.stage3_minutes"]))` with a `comparison` column, concatenated. Assert that its IDs equal the comparison's IDs in `groups`. Write it to `frames / "discordance_outcomes.parquet"`.
  4. **Threshold table:** write `threshold_table(groups, A["discordance.threshold_pairs"], min_cell)` to `results / "discordance_threshold.csv"`. Read `min_cell` as `discordance_screen.py` does (`load_settings().project["egress"]["min_cell"]`), and get `results` from `OAI_RESULTS_DIR`.
- [ ] **Step 4: Watch them pass.** Run the fast checks.
- [ ] **Step 5: Commit.** Message: `feat(walking_steps): discordance outcomes frame, stop rule and threshold table`.

### Task 4: Per-comparison windows and the "walker at 40 only" column in stage 1

**Files:**
- Modify: `analyses/walking_steps/discordance.py` (new `comparison_windows`, `tv_values`; `screen` gains `extra`; `_md_table` shows the extra column when present)
- Modify: `analyses/walking_steps/discordance_screen.py`
- Test: `tests/test_walking_steps.py`

**Interfaces:**
- `comparison_windows(A, name: str) -> tuple[str, list[list[str]]]`. Returns `(anchor, change_windows)`, from `A["discordance.comparison_windows"][name]` when present, otherwise `(A["discordance.anchor_visit"], A["discordance.change_windows"])`.
- `tv_values(long, anchor, windows, steps, order) -> pl.DataFrame[ID, measure, censored, window, value, start_used, end_used]`. This is exactly the block in `discordance_screen.py` that builds `tv` (`level` plus `changes`), moved into a function with the anchor and windows as arguments. Window names are `level_{anchor}` and `change_{a}_{b}`.
- `screen(groups, values, kinds, A, *, min_cell, extra: pl.DataFrame | None = None)`. `extra` holds the IDs of `ONLY_LOW`, summarised like "No" (no SMD). The schema always has `persons_only40` (Int64) and `summary_only40` (String). With `extra=None` they are null and "". The same small-cell nulling as the other groups applies.
- `_md_table`: when any row has a non-empty `summary_only40`, add a column headed `ONLY_LOW` before the SMD column. When a measure is in `NEAR_DEFINITION`, show its name with the suffix " (near the definition)".

- [ ] **Step 1: Write the failing tests**

```python
ORDER = ["00", "01", "03", "05", "06", "08", "10"]  # already defined in the file: reuse it


def test_comparison_windows_override():
    A = {"discordance.anchor_visit": "06", "discordance.change_windows": [["00", "06"], ["06", "10"]],
         "discordance.comparison_windows": {"pase72": {"anchor": "08", "change": [["00", "08"], ["08", "10"]]}}}
    assert d.comparison_windows(A, "primary") == ("06", [["00", "06"], ["06", "10"]])
    assert d.comparison_windows(A, "pase72") == ("08", [["00", "08"], ["08", "10"]])


def test_tv_values_uses_comparison_anchor():
    long = pl.DataFrame({"ID": [1, 1, 1], "visit": ["00", "08", "10"], "measure": ["m"] * 3,
                         "value": [1.0, 4.0, 6.0], "censored": [False] * 3})
    tv = d.tv_values(long, "08", [["00", "08"], ["08", "10"]], 1, ORDER)
    got = {r["window"]: r["value"] for r in tv.iter_rows(named=True)}
    assert got == {"level_08": 4.0, "change_00_08": 3.0, "change_08_10": 2.0}


def test_screen_extra_group_is_summary_only():
    S, N, _ = d.GROUPS
    groups = pl.DataFrame({"ID": [1, 2, 3, 4], "group": [S, S, N, N]})
    values = pl.DataFrame({"ID": [1, 2, 3, 4], "measure": ["bmi"] * 4, "window": ["level_06"] * 4,
                           "value": [25.0, 27.0, 30.0, 32.0], "start_used": ["06"] * 4, "end_used": ["06"] * 4})
    plain = d.screen(groups, values, {"bmi": "continuous"}, A_TEST, min_cell=1).row(0, named=True)
    withx = d.screen(groups, values, {"bmi": "continuous"}, A_TEST, min_cell=1,
                     extra=pl.DataFrame({"ID": [2]})).row(0, named=True)
    assert plain["persons_only40"] is None and plain["summary_only40"] == ""
    assert withx["persons_only40"] == 1 and withx["summary_only40"].startswith("27.00")
    assert withx["smd"] == plain["smd"]
```

- [ ] **Step 2: Watch them fail.** Run: `uv run pytest tests/test_walking_steps.py -k "comparison_windows or tv_values or extra_group" -q`.
- [ ] **Step 3: Implement. Then change `discordance_screen.py`:**
  - Delete the module-level `level`, `changes` and `tv`.
  - In `screen_one(name)`, get `anchor, windows = d.comparison_windows(A, name)` and `tv = d.tv_values(long, anchor, windows, steps, order)`. Cache by `(anchor, tuple(map(tuple, windows)))` so the long table is windowed once per distinct anchor.
  - If `name` is in `A["discordance.threshold_pairs"]`, pass `extra=d.only_low(groups, name, A["discordance.threshold_pairs"][name])` to both `d.screen` calls.
  - The `WINDOWS` constant in `discordance.py` is no longer complete. Grep for its uses (`grep -rn "WINDOWS" analyses tests`). If only `discordance.qmd` uses window names, leave the Python constant as the default trio and add a comment saying `pase72` uses `level_08`, `change_00_08`, `change_08_10`.
- [ ] **Step 4: Watch them pass.** Run the fast checks; all existing screen tests must still pass.
- [ ] **Step 5: Commit.** Message: `feat(walking_steps): per-comparison anchors and the walker-at-40-only column in stage 1`.

### Task 5: Stage-3 model functions (numpy)

**Files:**
- Modify: `analyses/walking_steps/discordance.py`
- Test: `tests/test_walking_steps.py`

**Interfaces.** These were checked against exact 2×2 values before the plan was written. Copy them as given.

```python
Z95 = 1.959963984540054


def robust_glm(X: np.ndarray, y: np.ndarray, family: str, max_iter: int = 100, tol: float = 1e-10):
    """(coefficients, sandwich (HC0) covariance, converged) for a Poisson (log link) or gaussian
    (identity link) model. Poisson with sandwich SEs gives risk ratios for a 0/1 outcome (Zou 2004).
    """
    X = np.asarray(X, float)
    y = np.asarray(y, float)
    if family == "gaussian":
        bread = np.linalg.pinv(X.T @ X)
        beta = bread @ X.T @ y
        r = y - X @ beta
        meat = (X * r[:, None]).T @ (X * r[:, None])
        return beta, bread @ meat @ bread, True
    if family != "poisson":
        raise ValueError(f"family must be poisson or gaussian, not {family!r}")
    beta = np.zeros(X.shape[1])
    beta[0] = np.log(max(y.mean(), 1e-8))
    converged = False
    for _ in range(max_iter):
        mu = np.exp(X @ beta)
        step = np.linalg.pinv((X * mu[:, None]).T @ X) @ (X.T @ (y - mu))
        beta = beta + step
        if np.max(np.abs(step)) < tol:
            converged = True
            break
    mu = np.exp(X @ beta)
    bread = np.linalg.pinv((X * mu[:, None]).T @ X)
    r = y - mu
    meat = (X * r[:, None]).T @ (X * r[:, None])
    return beta, bread @ meat @ bread, converged


def contrast(beta: np.ndarray, cov: np.ndarray, c) -> tuple[float, float, float]:
    """Linear combination c'beta with its 95% Wald CI, on the coefficient scale."""
    c = np.asarray(c, float)
    est = float(c @ beta)
    se = float(np.sqrt(c @ cov @ c))
    return est, est - Z95 * se, est + Z95 * se
```

`interaction_effects(df, outcome, family, covariates, min_cell, x_kind) -> dict`:
- **Input:** `df` has `yes` (Boolean, the self-report), `x` (Float64, the measure, already standardized or 0/1), the `outcome` column (0/1 for Poisson, any number for gaussian) and the covariate columns. Rows with any null or NaN in those columns are dropped first.
- **Design:** columns `[1, yes, x, yes*x, *covariates]`.
- **Returns** keys:
  - `persons_yes, persons_no`;
  - `est_yes, est_yes_lo, est_yes_hi` = exp of contrast `[0,0,1,1,0…]`;
  - `est_no, est_no_lo, est_no_hi` = exp of `[0,0,1,0,0…]`;
  - `ratio, ratio_lo, ratio_hi` = exp of `[0,0,0,1,0…]`;
  - `converged`, and `note` (None or a reason).
  - All numbers are Python `float`/`int`, not numpy scalars.
- **Small cells:** return all estimates None with a note when either of these holds:
  1. `family == "poisson"` and any stratum (yes True/False) × outcome level (0/1) has fewer than `min_cell` people, or is empty. Note: `"fewer than the release threshold in an outcome level"`.
  2. `x_kind == "binary"` and any stratum × x level (0/1) has fewer than `min_cell` people, or is empty. Note: `"fewer than the release threshold in a measure level"`.

  For `family == "gaussian"`, rule 1 becomes: either stratum has fewer than `min_cell` people. Note: `"fewer than the release threshold in a stratum"`.
- **Constant measure:** if `x` has zero variance within either stratum, return None estimates with note `"measure constant in a stratum"`.
- **Not converged:** return the estimates with `converged=False` and note `"did not converge"`. The step nulls them later.

- [ ] **Step 1: Write the failing tests**

```python
def _two_by_two():
    # x=1: 30/100 walkers; x=0: 10/100  ->  RR 3
    x = np.r_[np.ones(100), np.zeros(100)]
    y = np.r_[np.ones(30), np.zeros(70), np.ones(10), np.zeros(90)]
    return x, y


def test_robust_poisson_se_matches_delta_method():
    x, y = _two_by_two()
    beta, cov, ok = d.robust_glm(np.c_[np.ones(200), x], y, "poisson")
    assert ok and np.exp(beta[1]) == pytest.approx(3.0)
    assert np.sqrt(cov[1, 1]) == pytest.approx(np.sqrt(0.7 / 30 + 0.9 / 10))


def _stage3_frame():
    x, y = _two_by_two()
    # "no" stratum: x=1: 30/100, x=0: 20/100  ->  RR 1.5; interaction ratio 3 / 1.5 = 2
    y_no = np.r_[np.ones(30), np.zeros(70), np.ones(20), np.zeros(80)]
    return pl.DataFrame({"yes": [True] * 200 + [False] * 200, "x": np.r_[x, x],
                         "walker": np.r_[y, y_no], "age0": np.linspace(50, 70, 400)})


def test_interaction_effects_matches_two_by_two():
    r = d.interaction_effects(_stage3_frame(), "walker", "poisson", [], 1, "binary")
    assert r["est_yes"] == pytest.approx(3.0) and r["est_no"] == pytest.approx(1.5)
    assert r["ratio"] == pytest.approx(2.0)
    assert r["ratio_lo"] < 2.0 < r["ratio_hi"]
    assert (r["persons_yes"], r["persons_no"], r["converged"], r["note"]) == (200, 200, True, None)
    assert type(r["ratio"]) is float


def test_interaction_effects_with_covariate_converges():
    r = d.interaction_effects(_stage3_frame(), "walker", "poisson", ["age0"], 1, "binary")
    assert r["converged"] and r["ratio"] == pytest.approx(2.0, rel=1e-6)


def test_interaction_effects_small_cell():
    # the "yes" stratum has 40 walkers: 41 makes that outcome level too small
    r = d.interaction_effects(_stage3_frame(), "walker", "poisson", [], 41, "binary")
    assert r["ratio"] is None and "outcome level" in r["note"]


def test_interaction_effects_constant_measure():
    f = _stage3_frame().with_columns(pl.lit(1.0).alias("x"))
    r = d.interaction_effects(f, "walker", "poisson", [], 1, "continuous")
    assert r["ratio"] is None and r["note"] == "measure constant in a stratum"


def test_interaction_effects_gaussian_ratio_of_means_on_log_scale():
    rng = np.random.default_rng(1)
    n = 400
    yes = np.r_[np.ones(n // 2), np.zeros(n // 2)].astype(bool)
    x = rng.normal(size=n)
    logm = 3 + 0.5 * x + 0.3 * x * yes + rng.normal(scale=0.01, size=n)
    f = pl.DataFrame({"yes": yes, "x": x, "logm": logm})
    r = d.interaction_effects(f, "logm", "gaussian", [], 1, "continuous")
    assert r["est_yes"] == pytest.approx(np.exp(0.8), rel=1e-2)
    assert r["est_no"] == pytest.approx(np.exp(0.5), rel=1e-2)
    assert r["ratio"] == pytest.approx(np.exp(0.3), rel=1e-2)
```

- [ ] **Step 2: Watch them fail.** Run: `uv run pytest tests/test_walking_steps.py -k "robust or interaction_effects" -q`.
- [ ] **Step 3: Implement `robust_glm`, `contrast` and `interaction_effects`.**
- [ ] **Step 4: Watch them pass.** Run the fast checks.
- [ ] **Step 5: Commit.** Message: `feat(walking_steps): robust Poisson and linear models for the stage-3 interaction screen`.

### Task 6: Stage-3 step `discordance_interaction`

**Files:**
- Modify: `analyses/walking_steps/discordance.py` (new `stage3_measures`, `stage3_rows`)
- Create: `analyses/walking_steps/discordance_interaction.py`
- Modify: `analyses/walking_steps/analysis.toml`
- Test: `tests/test_walking_steps.py`

**Interfaces:**
- `stage3_measures(tv: pl.DataFrame, fixed: pl.DataFrame, anchor: str, comparison: str, exclude: list[str]) -> pl.DataFrame[ID, measure, value]`:
  - the comparison's level window (`window == f"level_{anchor}"`, `censored` False) from `tv`;
  - plus the fixed measures whose `comparison` is null or equals `comparison`;
  - minus `exclude` (`DEFINING` plus, for PASE comparisons, `discordance.self_report_context`).
- `stage3_rows(people: pl.DataFrame, measures: pl.DataFrame, kinds: dict[str, str], covariates: list[str], min_cell: int) -> pl.DataFrame`:
  - `people` has `ID, yes, walker, minutes` and the covariates, one row per person in the comparison.
  - For each measure:
    - **continuous:** standardize `value` to mean 0, SD 1 over the people with a value. Scale `"per SD"`; `level` null.
    - **binary:** use `value` as is (0/1). Scale `"1 vs 0"`.
    - **categorical:** one row per level other than the lowest code. `x = (value == level)`, with rows where `value` is null kept as null. `x_kind = "binary"`. Scale `"level vs lowest"`; `level` holds the code as a string.
  - Drop a covariate from the design when it is the measure itself (`age0`, `sex`).
  - Fit three outcomes:
    1. `"binary"`: `walker` (0/1), Poisson;
    2. `"any_minutes"`: `minutes > 0`, Poisson;
    3. `"log_minutes"`: `log(minutes)` among `minutes > 0`, gaussian.
  - **Columns:** `measure, level, kind, scale, outcome, persons_yes, persons_no, est_yes, est_yes_lo, est_yes_hi, est_no, est_no_lo, est_no_hi, ratio, ratio_lo, ratio_hi, converged, note`.
  - Set every estimate to null where `converged` is False.

- [ ] **Step 1: Write the failing tests**

```python
def _people(n=300, seed=3):
    rng = np.random.default_rng(seed)
    yes = rng.random(n) < 0.7
    age0 = rng.normal(62, 8, n)
    sex = (rng.random(n) < 0.6).astype(float)
    bmi = rng.normal(29, 5, n)
    minutes = np.where(rng.random(n) < 0.5, rng.gamma(2.0, 10.0, n), 0.0)
    return pl.DataFrame({"ID": np.arange(n), "yes": yes, "walker": (minutes > 15).astype(float),
                         "minutes": minutes, "age0": age0, "sex": sex, "bmi": bmi})


def test_stage3_rows_shapes_and_outcomes():
    p = _people()
    meas = p.select("ID", pl.lit("bmi").alias("measure"), pl.col("bmi").alias("value"))
    out = d.stage3_rows(p.drop("bmi"), meas, {"bmi": "continuous"}, ["age0", "sex"], min_cell=5)
    assert out["outcome"].to_list() == ["binary", "any_minutes", "log_minutes"]
    assert set(out["scale"]) == {"per SD"} and out["level"].null_count() == 3
    assert out.filter(pl.col("outcome") == "log_minutes")["persons_yes"].item() < out.filter(
        pl.col("outcome") == "binary")["persons_yes"].item()


def test_stage3_drops_covariate_equal_to_measure():
    p = _people()
    meas = p.select("ID", pl.lit("sex").alias("measure"), pl.col("sex").alias("value"))
    out = d.stage3_rows(p, meas, {"sex": "binary"}, ["age0", "sex"], min_cell=5)
    assert out.filter(pl.col("outcome") == "binary")["converged"].item() is True
    assert out.filter(pl.col("outcome") == "binary")["ratio"].item() is not None


def test_stage3_categorical_levels():
    p = _people()
    codes = (np.arange(p.height) % 3 + 1).astype(float)
    meas = pl.DataFrame({"ID": p["ID"], "measure": ["race"] * p.height, "value": codes})
    out = d.stage3_rows(p, meas, {"race": "categorical"}, ["age0", "sex"], min_cell=5)
    assert sorted(out.filter(pl.col("outcome") == "binary")["level"].to_list()) == ["2", "3"]


def test_stage3_measures_excludes_defining_and_uses_anchor():
    tv = pl.DataFrame({"ID": [1, 1], "measure": ["bmi", "bmi"], "censored": [False, False],
                       "window": ["level_08", "level_06"], "value": [30.0, 28.0],
                       "start_used": ["08", "06"], "end_used": ["08", "06"]})
    fixed = pl.DataFrame({"comparison": [None, "pase72", "primary"], "ID": [1, 1, 1],
                          "measure": ["sex", "steps", "wear_hr"], "value": [1.0, 5000.0, 14.0]})
    m = d.stage3_measures(tv, fixed, "08", "pase72", list(d.DEFINING))
    assert dict(zip(m["measure"], m["value"])) == {"bmi": 30.0, "sex": 1.0}
```

- [ ] **Step 2: Watch them fail.** Run: `uv run pytest tests/test_walking_steps.py -k stage3 -q`.
- [ ] **Step 3: Implement both functions, then the step script.** `discordance_interaction.py`:
  - **Docstring:** explain stage 3 in the same style as the other steps. Name it "aggregates only".
  - **Inputs:** read `discordance_groups`, `discordance_long`, `discordance_fixed` and `discordance_outcomes` from `OAI_FRAME_DIR`. Read `min_cell` as `discordance_screen.py` does. Check that `A["discordance.stage3_family"] == "poisson_robust"`, raising otherwise as `IMPLEMENTED` does there.
  - **Covariates:** `A["discordance.trend_covariates"]`, pivoted wide from the fixed rows with a null `comparison`, the same way `discordance_trends.R` builds `cov`.
  - **For each comparison:**
    1. `anchor, windows = d.comparison_windows(A, name)`;
    2. `tv = d.tv_values(...)`;
    3. exclude `DEFINING`, plus `discordance.self_report_context` when the self-report id starts with `"pase"`;
    4. `measures = d.stage3_measures(...)`;
    5. `people` = that comparison's outcomes joined to the covariates;
    6. `rows = d.stage3_rows(...)`, then add `comparison`, `area` (from `MEASURES`) and `account` (Task 7 adds it; in this task write `account` as null).
  - **Output:** sort by comparison (ledger order), outcome (`binary`, `any_minutes`, `log_minutes`), area and measure. Add `excludes_1 = ratio_lo > 1 or ratio_hi < 1` (null when `ratio` is null). Write `results / "discordance_interaction.csv"`.
  - **Printout:** per comparison and outcome, how many ratios have a CI excluding 1 against `0.05 ×` the number estimated.
  - **`analysis.toml`:** add the step:

```toml
[[steps]]
id = "discordance_interaction"
lang = "python"
stage = "local"
entry = "discordance_interaction.py"
needs = ["discordance_frame"]
```

  Then change `discordance_holm`'s `needs` to `["discordance_trends", "discordance_screen", "discordance_interaction"]`.
- [ ] **Step 4: Watch them pass.** Run the fast checks.
- [ ] **Step 5: Commit.** Message: `feat(walking_steps): discordance stage-3 interaction screen across everyone`.

### Task 7: Accounts of disagreement and the readout

**Files:**
- Modify: `analyses/walking_steps/discordance.py` (`ACCOUNT_LABELS`, `account_of`, `account_summary`, `render_interaction`, `render_accounts`; `render_markdown` gains arguments)
- Modify: `analyses/walking_steps/discordance_interaction.py` (fill `account`)
- Modify: `analyses/walking_steps/discordance_screen.py` (add an `account` column to `discordance_screen.csv`)
- Modify: `analyses/walking_steps/discordance_holm.py` (pass the new frames to `render_markdown`)
- Test: `tests/test_walking_steps.py`

**Interfaces:**
- `ACCOUNT_LABELS = {"device_week": "Device week", "time_frame": "Time frame", "change": "Change", "beyond_walking": "Activity reported beyond walking", "context": "Context"}`. The dict order is the output order.
- `account_of(measure: str, window: str, anchor: str, accounts: dict[str, list[str]], change_areas: list[str]) -> str` returns:
  - `"change"` if `window.startswith(f"change_{anchor}_")` and `MEASURES[measure][0] in change_areas`;
  - otherwise the one account whose list holds `measure`;
  - a `ValueError` if none or more than one holds it.

  Stage-3 rows use `window = f"level_{anchor}"`.
- `account_summary(screen: pl.DataFrame, interaction: pl.DataFrame, defining: dict[str, list[str]]) -> pl.DataFrame[comparison, account, leads, intervals, supported]`:
  - `leads`: the number of distinct measures in the main-rule screen (`censored` False) with band `"lead"`, not in that comparison's defining list.
  - `intervals`: the number of distinct measures with a `"binary"`-outcome stage-3 row where `excludes_1` is True.
  - `supported`: `leads + intervals > 0`, and null for `"context"`.
  - It has one row for every comparison × account, including zeros.
- `render_interaction(interaction, comparison) -> list[str]`:
  - per comparison: a line "Of N interaction ratios estimated (binary outcome), K have a 95% CI excluding 1; about M would by chance at 95%." (M = round(0.05 × N, 1));
  - then a table of the rows whose CI excludes 1, with columns: Measure, Account, Among "yes" (95% CI), Among "no" (95% CI), Ratio (95% CI);
  - the same short line for `any_minutes` and `log_minutes`, with no table.
- `render_accounts(summary, comparisons) -> list[str]`:
  - a `## Reading by account` section with a table: one row per account, one column per comparison, cells "supported (2 leads, 1 interval)", "not supported (0, 0)", or "context (3 leads, 0 intervals)".
  - Then one sentence per account naming the comparisons where it is supported, or "none".
  - Then the anchor-contrast sentence for time frame, built from `primary` against `pase48` and `pase72`:
    - primary supported and neither PASE: "Time frame measures stand out for the 96-month item and not for PASE walking, which asks about the past week near the device week; this fits the time frame account."
    - primary and at least one PASE: "Time frame measures stand out for the 96-month item and for PASE walking, so the time frame account alone does not explain the item's pattern."
    - primary not supported: "Time frame measures do not stand out for the 96-month item."
- `render_markdown(..., interaction: pl.DataFrame | None = None, accounts: pl.DataFrame | None = None)`: after stage 2, add `## Stage 3: who walks by the device, across everyone`, opened by a neutral explanation paragraph, then `render_interaction` per comparison, then `render_accounts`. When either frame is None or empty, write "Not yet run." under its heading.

  Use this explanation paragraph:

  > For each measure, a model across everyone in the comparison (those who said yes and those who said no) gives the measure's association with being a device walker among "yes" and among "no", as risk ratios per SD (or for 1 vs 0), adjusted for baseline age and sex. Their ratio asks whether the measure relates to device walking differently by self-report: a ratio near 1 means the measure is about walking in general, not about disagreement. Estimates and 95% CIs only; this is a screen, not a test.

- [ ] **Step 1: Write the failing tests**

```python
def test_every_measure_has_one_account():
    L = _ledger()["discordance"]
    accounts = L["accounts"]["value"]
    listed = [m for ms in accounts.values() for m in ms]
    assert len(listed) == len(set(listed)), "a measure is in two accounts"
    assert set(d.MEASURES) <= set(listed), set(d.MEASURES) - set(listed)
    assert list(d.ACCOUNT_LABELS) == ["device_week", "time_frame", "change", "beyond_walking", "context"]
    assert set(accounts) == set(d.ACCOUNT_LABELS)


def test_account_of_change_window():
    acc = {"context": ["womac_pain", "age"], "time_frame": [], "change": ["replaced_any"]}
    assert d.account_of("womac_pain", "level_06", "06", acc, ["knee", "health"]) == "context"
    assert d.account_of("womac_pain", "change_06_10", "06", acc, ["knee", "health"]) == "change"
    assert d.account_of("womac_pain", "change_00_06", "06", acc, ["knee", "health"]) == "context"
    assert d.account_of("age", "change_06_10", "06", acc, ["knee", "health"]) == "context"  # demographic
    with pytest.raises(ValueError):
        d.account_of("bmi", "level_06", "06", acc, ["knee", "health"])


def test_account_summary_counts_and_context():
    screen = pl.DataFrame({"comparison": ["primary"] * 3, "censored": [False] * 3,
                           "measure": ["age", "steps", "sex"], "window": ["fixed"] * 3,
                           "band": ["lead", "lead", "lead"], "account": ["time_frame", "context", "context"]})
    inter = pl.DataFrame({"comparison": ["primary"], "measure": ["bmi"], "outcome": ["binary"],
                          "excludes_1": [True], "account": ["device_week"]})
    s = d.account_summary(screen, inter, {"primary": list(d.DEFINING)})
    row = lambda a: s.filter(pl.col("account") == a).row(0, named=True)  # noqa: E731
    assert (row("time_frame")["leads"], row("time_frame")["supported"]) == (1, True)
    assert (row("device_week")["intervals"], row("device_week")["supported"]) == (1, True)
    assert row("context")["leads"] == 1 and row("context")["supported"] is None   # steps excluded
    assert row("change")["supported"] is False and s.height == 5
```

Extend `test_discordance_text_is_neutral`: also pass a small `interaction` and `accounts` frame (reuse the ones above) to `render_markdown`. Add `"misreport"` to its banned words. Also assert that `"Activity reported beyond walking"` is in the text.

- [ ] **Step 2: Watch them fail.** Run: `uv run pytest tests/test_walking_steps.py -k "account or neutral" -q`.
- [ ] **Step 3: Implement, then wire the steps:**
  - **`discordance_screen.py`:** add `account` to each screen row with `account_of(measure, window, anchor_of_that_comparison, ...)`, using `"fixed"` windows as level.
  - **`discordance_interaction.py`:** fill `account` with `window = f"level_{anchor}"`.
  - **`discordance_holm.py`:** read `discordance_interaction.csv` and build `account_summary`. The defining list per comparison is `DEFINING`, plus `self_report_context` for PASE comparisons, as it already builds `self_report_measures`. Pass both to `render_markdown`.
- [ ] **Step 4: Watch them pass.** Run the fast checks, including `test_discordance_md_has_one_writer`.
- [ ] **Step 5: Commit.** Message: `feat(walking_steps): accounts of disagreement and the stage-3 readout`.

### Task 8: Stage 2 on the four trend comparisons only

**Files:**
- Modify: `analyses/walking_steps/discordance_trends.R`
- Test: `tests/test_walking_steps.py` (a text check; R is not run in the fast tests)

- [ ] **Step 1: Write the failing test**

```python
def test_trends_use_trend_comparisons():
    r = (ANALYSIS_DIR / "discordance_trends.R").read_text()
    assert 'A[["discordance.trend_comparisons"]]' in r
```

- [ ] **Step 2: Watch it fail, then change the R script.** Replace the line that sets `comparisons <- names(A[["discordance.comparisons"]])` with:

```r
trend_comparisons <- as.character(unlist(A[["discordance.trend_comparisons"]]))
unknown_tc <- setdiff(trend_comparisons, names(A[["discordance.comparisons"]]))
if (length(unknown_tc)) stop("trend comparisons not in discordance.comparisons: ", paste(unknown_tc, collapse = ", "))
comparisons <- trend_comparisons
```

  Update the header comment to say stage 2 runs on `discordance.trend_comparisons`. `discordance_holm.py` needs no change, because Holm families are per comparison that appears.
- [ ] **Step 3: Watch it pass.** Run the fast checks.
- [ ] **Step 4: Commit.** Message: `feat(walking_steps): stage-2 trajectories on the four trend comparisons`.

### Task 9: Report document, README and a real-data run

**Files:**
- Modify: `analyses/walking_steps/discordance.qmd`
- Modify: `analyses/walking_steps/README.md` (the Part 4 section)
- Test: `tests/test_walking_steps.py` (`test_discordance_report_labels_and_wording`, extended)

The report has hard-coded text from the 2026-11-16 build: "100 or more steps a minute", `COMP` and `COMP_SHORT` with three comparisons, `WINDOWS` with the 06 windows, and sentences naming `counts_mv` and `pase48` as "the two replications". Read the whole file first.

- [ ] **Step 1: Extend the report test.** In `test_discordance_report_labels_and_wording` add:

```python
    for name in ("pase72", "item96_100", "pase48_100"):
        assert name in qmd
    for w in ("level_08", "change_00_08", "change_08_10"):
        assert w in qmd
    assert "discordance_interaction.csv" in qmd and "discordance_threshold.csv" in qmd
    assert "Activity reported beyond walking" in qmd
    assert "100 or more steps a minute" not in qmd
```

- [ ] **Step 2: Edit `discordance.qmd`:**
  1. **`COMP`, `COMP_SHORT` and the groups table:** add the three new comparisons, with labels "PASE 72 mo", "Item, 100 steps/min" and "PASE 48 mo, 100 steps/min". Relabel `primary` to "Primary: 96-month item, step bouts at 40 steps/min".
  2. **`WINDOWS`:** add `level_08 = "Level at 72 mo"`, `change_00_08 = "Change 0 to 72 mo"`, `change_08_10 = "Change 72 to 96 mo"`.
  3. **Groups text:** replace "10 or more minutes at 100 or more steps a minute (step bouts)" with text that reads the cadence from the ledger: 40 for the primary and the PASE comparisons, 100 for the `_100` twins.
  4. **Replications:** where the text loops over `c("counts_mv", "pase48")` as "the two replications", loop over every non-primary comparison instead, and say "the other comparisons".
  5. **New section "How the threshold moves people":** a table from `discordance_threshold.csv`, with rows = group at 100, columns = group at 40, per pair. Then one sentence: how many "Yes, not a step walker" at 100 are step walkers at 40.
  6. **New section "Stage 3: across everyone":** a forest plot from `discordance_interaction.csv` (binary outcome): the ratio and 95% CI per measure. Facet by account in `ACCOUNT_LABELS` order, with primary and the two PASE comparisons side by side, a log x-axis, and a vertical line at 1. Add a short table of the `any_minutes` and `log_minutes` ratios whose CI excludes 1. Add one sentence on the count of intervals excluding 1 against the number expected by chance.
  7. **New section "Reading by account":** the same account table as `DISCORDANCE.md`, read from the CSVs, not re-derived differently. If that is awkward in R, have `discordance_holm.py` also write `discordance_accounts.csv` (the `account_summary` frame; it has no person counts, only counts of measures), and read that.
  8. **Wording:** keep the existing neutral sentence on how to read the groups. Add the time-frame anchor-contrast sentence.
- [ ] **Step 3: Update `README.md`, Part 4.** Add:
  - the 2026-12-02 revision in two sentences;
  - the new outputs (`discordance_threshold.csv`, `discordance_interaction.csv`, `discordance_accounts.csv` if made) to the outputs table;
  - the new step to the run notes.
- [ ] **Step 4: Run on real data.**

```bash
uv run oai run walking_steps
uv run oai check-egress ~/oai-work/results/walking_steps/default
uv run oai report walking_steps
pdftotext ~/oai-work/results/walking_steps/default/discordance.pdf - | grep -iE "bias|over-?report|false positive|correction|misclassif|misreport" || echo "wording ok"
```

Expected:
- **Run:** every step completes. The frame step prints group sizes, with `item96_100` 341 / 910 / 314 and `primary` "No" 314. If it raises the stop rule, stop the plan and report.
- **`discordance_flow.csv`:** has six comparisons.
- **`discordance_screen.csv`:** `pase72` rows use the `level_08`, `change_00_08` and `change_08_10` windows. `primary` and `pase48` have a non-empty `summary_only40` on most rows.
- **`discordance_trends.csv`:** has only the four trend comparisons.
- **`discordance_interaction.csv`:** has three outcomes per comparison, no `persons_*` value from 1 to min_cell−1, and an `account` on every row.
- **Egress:** 0 problems.
- **Report:** the PDF renders. Look at every page as an image: labels readable, no overlaps, facets in account order. The wording check prints "wording ok".
- [ ] **Step 5: Run the fast checks, then commit.** Message: `feat(walking_steps): discordance report and README for the 2026-12-02 revision`.

### Task 10: Pull request

- [ ] **Step 1: Push and open a draft PR into `main`.**
  - Title: `feat(walking_steps): discordance revision (40 steps/min, PASE 72, stage 3, accounts)`.
  - Body:
    - "Before:" and "After:" paragraphs;
    - the Task 0 group sizes at 40 and 100 for the item and both PASE visits;
    - per comparison, how many stage-3 ratios exclude 1 against the number expected by chance;
    - which accounts are supported for `primary`, `pase48` and `pase72`;
    - anything the plan said to do that was done differently, and why.
- [ ] **Step 2: Report to the user** with the PR link and the same three facts. Do not merge; merging is the user's call.
