# Realignment: classify every node as OBSERVATION or FORECAST, and
# deduplicate the evidence at the level of the physical variable

**A critical evaluation of the agri-CRMA development against a cleaner
organising axis than "Options 1–4". Triggered by a real limitation in the
wflow.jl route that the TAMSAT/JULES soil-moisture product dissolves.**

Status: **evaluation + plan.** No code changed by this document. Companions:
`asap/asap-crma-implementation-plan.md` (the Options 1–4 framing this reframes),
`pipeline/evidence_nodes.md` (per-node data sources), `asap/note.txt` (ASAP /
ICPAC East Africa Agriculture Warning Explorer field notes),
`evidence-completeness-and-ground-truth.md`.

---

## 0. The trigger — a real limitation in the wflow.jl route

Every node in the BN is an **anomaly** — "how unusual is this *for here*" —
except one. `cur`, `trn` are SPI (standardised departures); `def`/`spa`/`tail`
are RP-exceedance against a fitted climatology; CDI's `smang` and `fpanv` are
anomalies; `fpar` is a z-score. **Only `wrsi10` is absolute**: it is binned on
fixed FAO WRSI bands (50/65/80), because turning wflow WRSI into an anomaly
would require a **multi-decadal climatological wflow run per basin** — a heavy,
per-case simulation we do not have and did not plan. So the one node meant to
be the agricultural spine speaks a different language ("absolute crop water
satisfaction") from every other node ("unusual for this place and season").

**TAMSAT / JULES soil moisture dissolves this limitation.** The University of
Reading TAMSAT soil-moisture product
(`research.reading.ac.uk/tamsat/soil-moisture/`, JASMIN store
`gws-access.jasmin.ac.uk/public/tamsat/soil_moisture/data/v2.3.1/`) provides:

- `sm_c4grass` — the **soil-moisture availability factor for C4 grasses** (JULES
  `beta`/`fsmc`, 0–100), *the variable TAMSAT explicitly recommends for
  agricultural drought monitoring of maize* — i.e. a ready-made WRSI analogue;
- **observations 1 Jan 1983 → present** AND **forecasts to 160 days** (via the
  TAMSAT-ALERT system) in one consistent product;
- **anomalies already computed** against a **2001–2020 climatology**;
- daily/pentadal/dekadal/monthly/seasonal, 0.25° over all Africa+Madagascar,
  **~2-day latency**, netCDF, CC-BY-4.0.

That is precisely the long climatological baseline wflow.jl lacks — **for free,
both tenses, with anomalies.** It reframes wflow.jl from "the agricultural
spine" to "one implementation of the soil-moisture signal, kept for
independence" (see §7).

---

## 1. Why "Options 1–4" is the wrong axis

The Options framing organised work by *which ASAP mechanism / which new stream*
(crop-mask, FPAR rung, phenology, TAMSAT). Useful for sequencing, but it
**cross-cuts the one distinction that actually governs correctness**:

> Is this evidence about what **has already happened** (an OBSERVATION — the
> antecedent condition), or about what **is expected to happen** (a FORECAST)?

Two consequences of ignoring that axis:

1. **The met/crop cut we built does not match it.** `met_risk` mixes
   observations (`cur`, `trn`, `cdi`) with forecast (`def`, `spa`, `tail`);
   `crop_stress` mixes forecast (`wrsi10` from wflow) with observation (`fpar`).
   The divorce-parents structure is sound, but it is divorced along the *wrong
   seam* for reasoning about correlation and for talking to users ("this is what
   we've seen" vs "this is what we expect").

2. **Variable-level duplication stayed invisible.** Several nodes are
   **composites that silently re-use the same physical variable**, so the
   "independent parents" assumption is violated in ways the Options framing
   never surfaced. I have been fixing these **one at a time** — fAPAR-in-CDI
   (`--fapar-source none`), `wrsi10`↔`cur`, `def`/`spa`/`tail` — which is
   whack-a-mole. The right move is to catalogue the **atoms** and enforce **one
   representation per physical variable**.

---

## 2. The atoms — a physical-variable catalogue

The evidence is built from a small set of **physical variables**, each of which
can appear in several products and inside several composites. Duplication is a
property of the *variable*, not the node.

| Physical variable | Tense | Product(s) available | Currently enters via | Duplication today |
|---|---|---|---|---|
| **Precipitation deficit (SPI)** | observation | ERA5 SPI (`era5_ecmwf_pencil`); CHIRPS SPI (`chirps_spi_icechunk`) | `cur`, `trn` (ERA5) **and** inside `cdi` (CHIRPS SPI-1/3/9) | **YES** — `cur` (ERA5 SPI-3) and CDI (CHIRPS SPI-3) are the same variable, two products |
| **Soil moisture** | observation | GDO SMA (`smang`); **TAMSAT `sm_c4grass` (1983→, w/ climatology)**; Copernicus SWI (ASAP) | inside `cdi` (GDO `smang`) only | latent — TAMSAT not yet used; would duplicate GDO `smang` if both added |
| **Vegetation (fAPAR)** | observation | GDO `fpanv`; ASAP `zFPARc`+`mFPARd` | `fpar` node **and** inside `cdi` | **handled** — resolved by `cdi --fapar-source none` (policy, not accident) |
| **Water-satisfaction / crop water (AET/PET or β)** | observation *and* forecast | wflow WRSI (AET/PET); **TAMSAT `sm_c4grass`**; ASAP `zWSI` | `wrsi10` (wflow, forecast, absolute) | see §3 — wflow and TAMSAT are the same signal, different implementation |
| **Precipitation forecast** | forecast | **SEAS5.1 SPI-3** (`seas51_spi3_10km_icechunk_v2`); *future:* NOAA CFS SPI/SPEI | `def`, `spa`, `tail`, `agreement` | internal (fixed by the SEAS5 `λ_seas` discount) |
| **Phenological phase** | conditioner | rainfall onset + GDD (from forcing) | `phase` | none (it is a modifier, not stress) |

**Rule this catalogue implies:** *a physical variable is represented in exactly
one node.* If a composite (CDI, ASAP) already carries it, an atom node must not
re-add it — and vice versa. Every double-count I fixed this month is a special
case of violating that one rule.

---

## 3. The soil-moisture / crop-water knot (wflow ↔ TAMSAT ↔ CDI ↔ ASAP)

This is the crux. **Four things are all measuring "how water-stressed is the
crop":**

- **wflow.jl WRSI** = 100·ΣAET/ΣPET — a land-surface water balance (our run);
- **TAMSAT `sm_c4grass`** = JULES soil-moisture availability factor — a land-
  surface water balance (Reading's run), *with the long climatology wflow
  lacks*;
- **ASAP `zWSI`** = Z-score of the ASAP Water Satisfaction Index — a water-
  balance model output;
- **CDI's `smang`** = GDO soil-moisture anomaly — the soil-moisture term of the
  composite.

They are **not four independent parents.** They are four *implementations of one
latent* — the crop's realised water stress. Putting more than one in as an
independent node is the wrsi10↔cur bug at the level of the whole soil-moisture
signal. The resolution is the same one already in the engine: **one latent
(`crop_water_stress`), fed by the best available implementation, with the others
as alternatives/fallbacks — never as extra independent parents.**

Recommended primary: **TAMSAT `sm_c4grass`**, because it uniquely gives *both*
tenses (obs 1983→ and forecast to 160 d) *and* a ready anomaly. wflow.jl and CDI
`smang` become fallbacks / cross-checks (§7).

---

> **✅ THE FUSION RE-CUT IS BUILT (2026-07-15).** `drought_bn_ibf_v1.jl` gained
> `compute_observed_probs(cur, trn, fpar)`, `compute_forecast_probs(def, spa,
> tail, agreement, w10, phase)`, and `fuse_tense(observed, forecast)`, wired as a
> self-contained `--tense` path (`run_csv_tense`) that does NOT disturb the tested
> met/RxInfer machinery. Both scorers reuse the EXACT tuned weights and
> probability bins of `compute_risk_probs` (now interpolated so small modifiers
> stay visible), partitioned by tense — nothing calibrated is thrown away.
> Verified end-to-end (self-test 21 + a 4-case run): convergent-benign → Monitor
> (conf 0.60); convergent-severe → Review; **both divergence cases (forecast-
> leading AND obs-leading) → Assess with dropped confidence (~0.37)** — exactly
> the "go and look" response to a wide posterior — with an `obs_forecast_reading`
> column naming which tense leads. `--tense` is the realigned operational path;
> the old `--agri` (met/crop) and `--cdi` remain for back-compat. Still expert-
> tuned, not calibrated: `_TENSE_WMAX=0.6` (early-warning lean toward the worse
> tense) and `_TENSE_DIVERGE=0.3` (divergence widening). The fusion is currently
> **symmetric** in the two tenses — forecast-leading and obs-leading escalate
> equally; the asymmetry (how much more to trust a realised observation than an
> uncertain forecast) is the first calibration knob to add.

## 4. The realigned structure — OBSERVATION ⊕ FORECAST

Re-cut the divorce-parents hierarchy along tense. The machinery is unchanged;
only the grouping and the source assignments move.

```
 OBSERVATION branch  (antecedent — "what we have seen")
   precipitation deficit   (SPI, obs — ONE product)
   soil moisture           (TAMSAT sm_c4grass obs ; or GDO smang)
   vegetation              (fAPAR zFPARc, mFPARd-guarded)
   trend                   (SPI slope)
        └─► observed_state (5)  ── (CDI/ASAP usable here as pre-fused
                                     convergence, IF atoms are removed — §5)
                                              │
 FORECAST branch  (outlook — "what we expect")                 │
   precipitation forecast  (SEAS5.1 SPI-3 → def/spa/tail/agreement ;
                            future: + NOAA CFS SPI/SPEI)        │
   soil-moisture forecast  (TAMSAT-ALERT sm_c4grass to 160 d,  │
                            PRIMARY ; wflow.jl WRSI ALTERNATIVE)│
        └─► forecast_state (5)                                  │
                                              │                 │
                                    observed_state ⊕ forecast_state
                                              │
                                        agri_risk (5) ─► CRMA
```

Why this seam is better than met/crop:

- **Correlation lives within a branch, where it is easy to discount.** SEAS5
  `def`/`spa`/`tail` are all forecast; TAMSAT-ALERT (SEAS-weighted) is forecast;
  their shared driver is contained in the forecast branch. Observations
  (different instruments, genuinely more independent) sit apart.
- **It is the users' own language.** "What we have seen" vs "what we expect" is
  exactly the observation/forecast split ICPAC's Agriculture Warning Explorer
  and ASAP already present. It maps to the two-speed reality
  (`evidence-completeness-and-ground-truth.md` §4): observations are the
  low-latency current picture; forecasts are the outlook.
- **It makes the antecedent explicit.** "Observation = antecedent condition" is
  the standard IBF framing; the BN gains a clean "current agricultural state"
  node that a bulletin can report on its own.

---

## 5. Deduplication policy (one representation per physical variable)

1. **Precipitation deficit (obs):** pick **one** SPI product. ERA5 (`cur`/`trn`,
   1940→) or CHIRPS (higher-res, rainfall-native) — not both as independent
   evidence. If CDI is used as a convergence composite, `cur` must either be
   dropped or explicitly discounted against the CHIRPS-SPI term inside CDI.
2. **Vegetation:** GDO fAPAR lives in **`fpar` XOR CDI**, never both. Already
   enforced via `cdi_data_prep.py --fapar-source none`; promote it from "a flag
   you must remember" to a stated invariant.
3. **Soil moisture / crop water:** **one** latent, primary = TAMSAT
   `sm_c4grass`; GDO `smang`, ASAP `zWSI`, wflow WRSI are alternatives, chosen by
   availability, never summed.
4. **Convergence composites (CDI, ASAP):** they are *useful* — a pre-fused
   convergence-of-evidence signal encodes real agronomic wisdom. But a composite
   **XOR its atoms**. Two coherent configurations existed:
   - **Composite-led:** use CDI/ASAP as the observed-state summary; do not also
     add SPI/fAPAR/SMA atoms. Simplest; loses within-composite tuning.
   - **Atom-led:** use the atoms (SPI, fAPAR, soil moisture) as separate
     observation nodes; use CDI/ASAP only as an *external cross-check layer*, not
     as BN evidence. More control; more nodes to author.
   The engine did an *incoherent third thing* — CDI as a node **plus** `cur`
   (ERA5 SPI) **plus** `fpar` — which is why the ad-hoc discounts were needed.

   > **DECIDED (2026-07-14): ATOM-LED.** The BN consumes the atoms — SPI
   > (precip), fAPAR (vegetation), soil moisture — as separate observation
   > nodes. **CDI is removed as an evidence node** and retained ONLY as an
   > independent cross-check, because it is a composite of those same atoms and
   > feeding it back would double-count them. CDI is still computed and reported
   > — it must be, to **verify against the ICPAC East Africa Drought Watch
   > (EADW)** and to keep the recognised CDI product in the operational picture —
   > but it never enters the posterior. Implemented in `pipeline/cdi_crosscheck.py`
   > (CDI-vs-EADW reconciliation + observation↔forecast co-occurrence, posterior
   > untouched). Two consequences: (a) the fAPAR double-count is resolved
   > **structurally** — CDI is not evidence, so `--fapar-source none` is no longer
   > needed and the cross-check CDI should be the FULL CDI (with fAPAR) to match
   > EADW; (b) the operational BN run drops `--cdi`, and the `λ`-discounts that
   > existed to paper over CDI↔atom overlap are no longer load-bearing for CDI.

---

## 6. Critical evaluation — is this a rewrite or a reorganisation?

**Mostly reorganisation.** What already exists and survives unchanged:

- The **divorce-parents fusion** (two 5-state branches → `agri_risk` by the sum
  rule): re-labelled `met/crop` → `observation/forecast`, same CPT shape.
- Every **categoriser** (`categorize_current_spi3`, `_deficit`, `_wrsi10`,
  `_fpar`, `_cdi`) — the atoms are unchanged.
- **Soft evidence**, **identity-state no-ops**, **staleness handling**, the
  **correlation discounts** (`λ_seas`, `λ_agri`) — all reusable, and several
  become *unnecessary* once the atoms are deduplicated at source.
- The **CRMA ladder**, cost-loss rule, entropy confidence.

What genuinely changes:

- **Re-cut the two branches along tense.** `compute_agri_risk_probs` takes
  `observed_state` and `forecast_state` instead of `met_risk` and `crop_stress`.
  Both are still 5-state; the CPT is re-authored, not re-architected.
- **Add TAMSAT `sm_c4grass` as a first-class dual-tense node** (a new prep,
  `tamsat_sm_prep.py`: obs from the JASMIN store, forecast from TAMSAT-ALERT).
  This subsumes Option 4 and *replaces* `wrsi10` as the primary crop-water
  signal.
- **Move `wrsi10` (wflow) to "alternative crop-water source".** Its prep stays;
  its role changes from primary to fallback/independence hedge.
- **Enforce the one-representation rule** — likely dropping either `cur` or the
  SPI term of CDI, and standardising the `fpar`-XOR-CDI choice.

Net: **new code is one prep + a CPT re-author + a source-selection policy.**
Everything hard (the fusion, the categorisers, the discounts, the tests) is
done. This is the "simple reorganisation of already-done work" the direction
suggested — with one substantive addition (TAMSAT dual-tense) that also *removes*
a limitation (the wflow climatology gap) rather than adding surface.

---

## 7. wflow.jl's rightful place after the realignment

Not the spine — but **not discarded**, for three concrete reasons:

1. **Independence / sovereignty hedge.** TAMSAT is a third-party API. A regional
   centre that depends on one external service for its agricultural spine is one
   outage or policy change from dark. wflow.jl is **self-hosted**: if TAMSAT
   `sm_c4grass` is unavailable, the forecast soil-moisture node falls back to
   wflow with no change to the BN. Same design as every other graceful-
   degradation path.
2. **The flood tail, which TAMSAT does not give.** wflow.jl produces **discharge
   and runoff** — the *wet* hazard. `sm_c4grass` is a dry-side variable only. The
   dual-hazard claim ("one field, one posterior, two tails") is **wflow's alone**
   to deliver (`flood_lik`, the proposed Option 5). This is where wflow is
   irreplaceable.
3. **A future high-resolution / basin-specific / long-run option.** Once a
   multi-decadal climatological wflow run exists per basin, `wrsi10` can become
   an anomaly too and stand beside TAMSAT as a genuine cross-check at finer
   resolution than 25 km.

So wflow moves from *primary crop-water source* to *(a) forecast fallback,
(b) the sole flood-tail provider, (c) a future high-res anomaly source*. Nothing
built is wasted; its dependency risk is removed.

---

## 8. Mapping Options 1–4 into the new frame (nothing is lost)

| Old option | New home | Change |
|---|---|---|
| **1** crop-mask + `wrsi10` (wflow) | FORECAST branch → soil-moisture forecast, **as the wflow ALTERNATIVE** | demoted from primary to fallback; crop-weighting + CAF gate stay |
| **2** `fpar` vegetation node | OBSERVATION branch → vegetation atom | unchanged, but the `fpar`-XOR-CDI rule becomes an invariant |
| **3** `phase` phenology | conditioner on the crop-water interpretation (spans both tenses) | unchanged |
| **4** `wrsi_seas` (TAMSAT) | **PROMOTED** — TAMSAT `sm_c4grass` becomes the primary soil-moisture node in **both** branches (obs 1983→ *and* forecast to 160 d) | from "orthogonal monthly add-on" to the spine of the soil-moisture evidence |
| **5** `flood_lik` (proposed) | FORECAST branch → the wet tail, **wflow-only** | this is now wflow's headline role |

The reorganisation *raises* Option 4 from a side-quest to the centre, and gives
the already-built Options 1–3 a coherent home.

---

## 9. Recommended sequence

1. **`tamsat_sm_prep.py`** — ingest `sm_c4grass` obs (JASMIN, 1983→) + its
   anomaly, and the TAMSAT-ALERT forecast. One prep, two tenses. Schema already
   pinned by `tamsat_alert_probe.py`.
2. **Re-cut the fusion** `met/crop → observation/forecast`; re-author the
   `agri_risk` CPT on the two tense-branches. Reuse the sum-rule fusion and the
   discounts.
3. **Enforce one-representation-per-variable** — resolve `cur` vs CDI-SPI, fix
   the `fpar`-XOR-CDI invariant, make `wrsi10` the wflow *fallback* for the
   forecast soil-moisture node.
4. **Option 5 `flood_lik`** from the same wflow runs — the dual-hazard payoff.
5. Fold in the still-pending cross-cutting fixes (staleness discount, evidence
   ledger, ground virtual-evidence channel) — all unaffected by the re-cut.

---

## 10. Honest limits

- **This does not eliminate correlation, it relocates it.** TAMSAT-ALERT is
  SEAS5/S2S-weighted, so the forecast soil-moisture node and the SEAS5 SPI nodes
  still share a driver *within the forecast branch* — the same `λ`-discount
  applies, in one place. Obs/forecast is a *cleaner* seam, not a magic one.
- **Choosing one SPI product discards information.** ERA5 and CHIRPS genuinely
  differ (reanalysis vs rainfall-native). The honest move is one primary + the
  other as a logged cross-check, not pretending they are interchangeable.
- **TAMSAT dependency is real** even as primary — hence wflow as the sovereignty
  hedge (§7). The fallback must be *tested*, not just declared.
- **The wflow anomaly gap is deferred, not solved.** Until a climatological
  wflow run exists, `wrsi10` stays absolute-FAO and is therefore a *weaker*
  fallback than TAMSAT (absolute vs anomaly). That is acceptable for a fallback;
  it would not be for a primary — which is the whole argument for the swap.
- **No code was changed by this document.** It is a critical evaluation and a
  plan; the re-cut is scoped in §6/§9 but not yet built. The existing Options-1–2
  code remains correct under its current labels until step 2 re-cuts it.
