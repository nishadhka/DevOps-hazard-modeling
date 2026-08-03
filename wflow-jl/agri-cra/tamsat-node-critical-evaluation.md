# Critical evaluation: the TAMSAT evidence node, against measured data

**Companion to `observation-forecast-realignment.md`.** That document proposes
promoting TAMSAT `sm_c4grass` to the primary dual-tense soil-moisture node
(§3, §4, §9 step 1). This evaluates that proposal against a working
implementation: the TAMSAT-ALERT API was actually run, both archives were
downloaded and inspected, and the numbers below are measured, not cited.

Evidence base: `ic-tamsat_alert_api` @ `462cab1` — `DATA_CATALOG.md` (chunk
layouts, coverage), `V231_SWAP_NOTES.md` (A/B validation), `METHODOLOGY.md`
§5–6 (drought decision + weighted-vs-unweighted measurement).

Status: **evaluation only. No code changed in this repo by this document.**

---

## 0. Verdict

**The direction is right; one load-bearing premise is factually wrong, and
implementing the plan as written would produce sign-flipped anomalies.**

- ✅ §0's core claim stands: `wrsi10` is absolute because wflow has no
  climatology, and TAMSAT *does* dissolve that — v2.3.1 ships
  `-anomalies` and `-climatology` products, 1983→present, verified present.
- ❌ §0's claim that TAMSAT gives observations *and* forecasts **"in one
  consistent product"** is **false**. They are two archives, two variable names,
  two baselines, and two coverage periods.
- ⚠️ **Measured consequence**: the observation product's climatology sits
  **25–27 % below** the forecast product's baseline. Computing an anomaly across
  them **flips the drought signal** — verified on OND 2022 Kenya.

The realignment survives this. In fact the **tense-split architecture is what
makes the fix natural** (§3 below) — so this finding strengthens §4 rather than
undermining it. But `tamsat_sm_prep.py` (§9 step 1) must be built to a different
contract than the document specifies.

---

## 1. The two-archive problem (correcting §0)

| | **observation tense** | **forecast tense** |
|---|---|---|
| archive | `soil_moisture/data/v2.3.1/` | `tamsat_alert/forecasts/` |
| variable | `sm_c4grass` | `beta_c4grass` |
| coverage | **1983 → present** | **2022-08-16 → present** |
| file | ~0.9 MB per day | **3.65 GB per issue date** |
| ensemble | none — single best estimate | `ens_year` = 2005–2019 (15 analogues) |
| baseline | anomalies vs **2001–2020** | analogue years **2005–2019** |
| chunking | `[1,292,278]` zlib | contiguous, uncompressed |

I enumerated the full v2.3.1 tree: `daily/ pentadal/ dekadal/ monthly/
seasonal/` plus `-anomalies` and `-climatology`. **There is no ensemble or
forecast product anywhere in it.** The forward ensemble exists only in the
separate `tamsat_alert/` archive. The "160 days" in §0 is real, but it comes
from the *other* product.

### The measured consequence
Running the identical TAMSAT-ALERT forecast with each historical source (same
forecast ensemble, only the climatology swapped), OND 2022, Kenya box:

| field | with legacy/ALERT climatology | with v2.3.1 climatology |
|---|---|---|
| climatological mean β | 34.40 | **25.13** (−27 %) |
| forecast mean β | 30.68 | 29.90 (same file) |
| **percent anomaly** | **88 % — drier than normal** | **130 % — wetter than normal** |
| **P(lowest tercile)** | **0.62** | **0.19** |

Verified at grid-cell level (37.1 °E, 0.6 °N, Oct 2015): legacy **12.61** vs
v2.3.1 **9.58** — a genuine SMAP-recalibration difference between product
versions, not a pipeline bug.

**For a BN whose entire premise is "how unusual is this *for here*", feeding it
an anomaly computed across mismatched baselines is worse than feeding it the
absolute `wrsi10` it was meant to replace.** OND 2022 was the fifth consecutive
failed season in the Horn; the cross-baseline anomaly would have called it wet.

---

## 2. This is §5's own rule, one level down

The document's deduplication policy (§5) enforces *one representation per
physical variable*. The failure above is the same class of error at the level of
the **baseline**: two representations of "normal" for one physical variable.

Proposed addition to §5:

> **6. One baseline per variable.** An anomaly must be computed against the
> climatology of the *same product version* that produced the value. Anomalies
> from different product versions of the same variable are not interchangeable
> and must never be differenced or pooled. Where obs and forecast tenses come
> from different products, each carries its own baseline and they are compared
> only as *tenses*, never normalised into one another.

---

## 3. Why the tense split is the right home for this fix

The obs/forecast re-cut (§4) accommodates the two-archive reality **better than
the met/crop cut would have**, because the two tenses are already separate
branches with separate CPTs:

```
OBSERVATION branch:  v2.3.1 sm_c4grass  +  v2.3.1 2001–2020 anomaly   ← self-consistent
FORECAST branch   :  TAMSAT-ALERT beta  +  2005–2019 analogue spread  ← self-consistent
                              └── fused as TENSES, never cross-normalised ──┘
```

Each branch is internally coherent; the fusion compares *state probabilities*
(5-state categoricals), not raw β. So the baseline mismatch never has to be
reconciled — provided the prep is written to keep each tense on its own
baseline. That is a **contract on `tamsat_sm_prep.py`**, and it should be stated
in §9 step 1, which currently reads "one prep, two tenses" as though the two
tenses were interchangeable slices of one cube. They are not.

**Concrete revision to §9 step 1:**
> `tamsat_sm_prep.py` — two tense-specific ingesters that never share a
> baseline: (a) **obs** from v2.3.1 (`sm_c4grass`, its own 2001–2020 anomaly
> product); (b) **forecast** from `tamsat_alert/forecasts` (`beta_c4grass`,
> ensemble-vs-analogue-climatology). Emit **categorical state probabilities per
> tense**, not raw β, so the fusion never differences them.

The exact emission contract is in §9 below.

---

## 4. Season coverage — can it serve an operational agri advisory?

The forecast archive holds **282 issue dates, 2022-08-16 → 2026-07-13**.
Mapped onto East African cropping seasons:

| season | forecast issue dates available |
|---|---|
| OND 2022 | 29 |
| MAM 2023 | 25 |
| OND 2023 | 24 |
| MAM 2024 | 26 |
| OND 2024 | 20 |
| MAM 2025 | 19 |
| OND 2025 | 24 |
| MAM 2026 | 31 |

**Operationally: comfortable.** ~20–30 issue dates per season (every 2–5 days)
is ample for a dekadal or monthly advisory cycle, and matches the ~2-day latency
claim. Both EA seasons are fully covered, and the 150-day forecast horizon spans
a full maize season (140 days) — though only if the forecast is issued near
planting; a mid-season re-forecast cannot reach end-of-season past day 150.

**For calibration: thin, and this is the real constraint.** Only **8 seasons**
of forecast history exist. The BN's tense-fusion knobs (`_TENSE_WMAX=0.6`,
`_TENSE_DIVERGE=0.3`) are expert-tuned, and the document itself flags the
obs/forecast asymmetry as "the first calibration knob to add". **Eight seasons —
of which the Horn's are dominated by one exceptional multi-season drought —
cannot calibrate that asymmetry.** Options: accept expert priors and say so;
or reconstruct pseudo-forecasts for pre-2022 seasons by re-running TAMSAT-ALERT
from archived initial conditions (expensive, and not something the public
archive supports).

This deserves to be stated in §10 (Honest limits): **the forecast tense has a
4-year record, not a 43-year one.** The doc's §0 phrasing ("observations 1983 →
present AND forecasts") invites the reader to assume both tenses are deep.

---

## 5. What already exists toward §9 step 1

A working implementation covers most of the prep, though built for crop-WRSI
rather than BN evidence (`ic-tamsat_alert_api`):

| §9 step 1 need | exists as | note |
|---|---|---|
| obs ingest (v2.3.1, cached) | `load_v231_sm` / `make_v231_beta_loader` | handles `lon/lat`→`longitude/latitude`, `0→NaN`, scale |
| forecast ingest (ALERT ensemble) | `load_alert_beta` | region-cropped |
| analogue-year identification | `et0_for_forecast` | reads `ens_year` (`long_name` = *"Year of driving data used for ensemble member"*) — **the driving year is stored explicitly, no guessing** |
| climatological distribution | `wrsi_climatology` | per-year, self-consistent baseline |
| **node-ready outputs** | `wrsi_summary` | `prob_below/normal/above`, `percent_anom`, `ens_mean/sd`, `clim_mean/sd` |

`wrsi_summary` already emits what `tamsat_alert_probe.py` says the node wants
(`wrsi_seas_pct_normal` ← `percent_anom`; tercile probabilities via the same
Normal-CDF construction). The gap to a BN node is **zonal aggregation plus the
tense-specific baseline contract of §3** — not new science. See §9.

Verified operationally: a full East Africa run (ICPAC domain, 15 members,
2005–2019 climatology, 140×119 grid) completes, and `prob_below` concentrates
over **Somalia, eastern Ethiopia and northern Kenya** for OND 2022 — the correct
answer for that season, derived without being told about it.

---

## 6. A measurement that cuts against Option 1 (and mildly for the swap)

`METHODOLOGY.md` §6 measures whether Kc·ET0 crop weighting changes decisions
versus plain seasonal-mean β, on the real 15-member EA ensemble:

- forecast field: **r = 0.986**, median difference −0.63 WRSI points;
- **drought decision: classification flips on only ~1.8 % of pixels** (P>0.5);
  alerted area 16.6 % vs 16.5 %.

Two consequences for this document:

1. **Supports §3's "one latent" argument, strongly.** If explicit crop-water
   weighting barely moves the decision, then wflow WRSI, TAMSAT β and ASAP zWSI
   are indeed implementations of one latent, not independent parents. The
   knot-resolution in §3 is empirically justified, not just theoretically.
2. **Weakens Option 1's cost/benefit** (§8: crop-mask + CAF gate). If the
   crop-specific weighting itself buys ~1.8 % of decisions, the crop-mask
   machinery should be justified by *targeting* (reporting only where the crop
   is grown) rather than by improved skill. Worth re-stating in §8, where
   Option 1 is demoted for a different reason (fallback status) than this one.

Caveat, stated in the source: that test isolates the *weighting* only — both
legs used the same crop-season window. It does **not** measure the likely-larger
benefits of crop-calendar-aligned seasons and crop differentiation.

---

## 7. Operational load — an argument §7 does not make but should

§7 defends wflow as a sovereignty hedge against TAMSAT dependency. Measured
operational facts sharpen that:

- **3.65 GB per forecast issue date.** A daily-polling operational pipeline over
  8 seasons × ~25 dates would move ~700 GB. That is a real dependency cost, not
  just an availability risk.
- **But it is the easiest possible fix**: the ensemble is **contiguous and
  uncompressed**, the textbook case for byte-range/virtual-Zarr access
  (`DATA_CATALOG.md` §4). Subsetting East Africa (20 % of the Africa grid) plus
  the needed members/dates should avoid nearly all of that transfer.
- The observation tense is cheap by comparison: ~0.9 MB/day (~330 MB/yr).

So the honest framing of the TAMSAT dependency is: **cheap on the observation
side, expensive on the forecast side, and the forecast side is fixable with a
VDS catalogue before it justifies falling back to wflow.**

---

## 8. Honest limits of this evaluation

- **Not tested against the BN.** Everything here concerns the data and the node
  inputs. No claim is made about the fusion, the CPTs, or the CRMA ladder.
- **One season, one region, one crop.** The 25–27 % baseline gap and the 1.8 %
  flip rate are from OND 2022 / East Africa / maize. The *direction* of the
  baseline gap is a documented product-version difference and should generalise;
  the magnitude may not.
- **`smcl`, `zWSI` and GDO `smang` were not compared numerically.** §3 asserts
  they are one latent; I verified that for wflow-style WRSI vs β, not for the
  GDO/ASAP products.
- **The v2.3.1 anomaly product was located but not ingested.** I built anomalies
  from the daily product against an explicit climatology instead. Using TAMSAT's
  own `-anomalies` (2001–2020) may be preferable for the obs tense — it removes
  a computation, but pins the obs baseline to 2001–2020, which differs from the
  forecast tense's 2005–2019 analogues. Under §2's proposed rule that is
  acceptable (each tense on its own baseline) but must be logged in the evidence
  ledger.

---

## 9. Next step to integrate with CRMA — the concrete contract

Neither document specified *how the node emits evidence*. The realignment's §9
step 1 says "one prep, two tenses"; §3 above fixes the baseline contract. The
remaining gap is the **column contract**, which the engine already pins — so the
next step is small and fully determined.

### 9.1 The interface the engine expects (read from `drought_bn_ibf_v1.jl`)

`wrsi10` is a **4-state** node (not 5 — the *branches* are 5-state, the evidence
node is 4):

| state | `wrsi10` | current (absolute FAO) |
|---|---|---|
| 1 | No_Stress | WRSI ≥ 80 |
| 2 | Mild | 65–80 |
| 3 | Moderate | 50–65 |
| 4 | Severe | < 50 |

A prep emits a CSV merged on `id` (HYBAS_ID as string). The engine prefers
**soft evidence** — `wflow_wrsi_prep.py` writes `w10_p1..w10_p4` as **pixel
fractions within the basin**, plus `wrsi10_value` (zonal median) and
`wrsi10_class` as fallbacks. `fpar_prep.py` follows the same shape with 5
states. **Copy that contract exactly** — no engine change is needed to accept a
TAMSAT-sourced node.

### 9.2 The one real design decision: re-band from absolute to anomaly

This is the whole point of §0. Keeping FAO bands would import TAMSAT and leave
the node still speaking "absolute". Instead categorise on a **standardised
anomaly**, using the cutoffs the engine already uses elsewhere — `fpar`'s
docstring states the convention is **−0.5 / −1.0 / −1.5** (SPI/CDI convention):

```
z = (β − clim_mean_β) / clim_sd_β        # per pixel, per tense, own baseline
  z ≥ −0.5   → 1 No_Stress
 −1.0 ≤ z < −0.5 → 2 Mild
 −1.5 ≤ z < −1.0 → 3 Moderate
  z < −1.5   → 4 Severe
```

Now every node in the BN says "how unusual is this *for here*" — the limitation
§0 opened with is closed, and it is closed **by re-banding**, not merely by
swapping the data source.

### 9.3 Two sources of spread — combine, don't pick

The existing preps derive `w10_p*` from **spatial** pixel fractions in the
basin. The forecast tense also has **ensemble** spread across the 15 analogue
members. Both are real and they answer different questions ("how much of the
basin is stressed" vs "how confident are we"). Recommended:

> per pixel → class probability from the ensemble (count members, or the
> Normal-CDF fit `wrsi_summary` already computes) → **average those
> probabilities over the basin's pixels** → `w10_p1..w10_p4`.

That propagates ensemble uncertainty *and* spatial heterogeneity into the soft
evidence, and degenerates to the existing pixel-fraction behaviour when the
ensemble is unanimous. For the observation tense there is no ensemble, so it is
pixel fractions of the observed anomaly class — identical to today's shape.

### 9.4 Sequence

1. **`tamsat_sm_prep.py`** — two subcommands (`--tense obs|forecast`), each on
   its own baseline (§3), zonal-aggregated to HYBAS_ID, emitting
   `w10_p1..w10_p4` on the anomaly bands of §9.2 plus `wrsi10_value`/`_class`.
   Reuse from `ic-tamsat_alert_api`: `load_v231_sm` / `make_v231_beta_loader`
   (obs), `load_alert_beta` (forecast), `wrsi_climatology` + `wrsi_summary`
   (per-pixel class probabilities). **New code is the zonal aggregation and the
   CSV emission** — roughly the size of `wflow_wrsi_prep.py`'s tail.
2. **Run it against an existing case** and diff the posterior versus the current
   `wflow_wrsi_prep.py` node on the same basins/date. Same interface, so this is
   a drop-in A/B: does the anomaly-banded TAMSAT node move CRMA actions relative
   to the absolute wflow node? That is the question the whole realignment rests
   on, and it is now answerable in one run.
3. **Only then** re-cut the fusion (realignment §9 step 2). Sequencing the prep
   first means the re-cut is validated against real evidence rather than
   authored blind.
4. Keep `wflow_wrsi_prep.py` wired as the fallback and **test the fallback path**
   (realignment §10 flags it as declared-but-untested).

### 9.5 What NOT to do first

- **Do not start with the VDS/Icechunk catalogue.** It is the right long-term
  answer to the 3.65 GB/date load (§7) but it optimises a pipeline whose
  evidence contract is not yet settled. Build the node, prove it moves
  decisions, then optimise the transport.
- **Do not calibrate the tense asymmetry yet** — 8 seasons (§4) cannot support
  it. Ship expert priors, log the limitation, revisit when the forecast archive
  is deeper.
