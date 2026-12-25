# Anchor tilt, deeper depth penalty, calmer stress trigger

## Change
Constant-only changes against the current head, no new code (6 strategy
files):
- `strategy/index.js`: ANCHOR_W 0.35 -> 1.2, ANCHOR_MOM 0.2 -> 0.15,
  MOM_DAMP 0.55 -> 0.48, QP_CAP 1.0 -> 1.39, DAILY_L2 1.8 -> 1.37,
  RAW_HEAD_W 0.5 -> 1.
- `strategy/execution.js`: BAND 1.4 -> 3 (wider cost-scaled no-trade band).
- `strategy/challenger.js`: SP_TILT 5.0 -> 3.9, MKT_DRIFT_GAIN 0.75 -> 0.65,
  BAND_BASE 0.024 -> 0.032.
- `strategy/joint-book.js`: AVERSION 38 -> 17, REFERENCE 55 -> 100,
  STRESS_HOLD 0.28 -> 0.29.
- `strategy/risk.js`: SYM_DEPTH_BETA 2.5 -> 5.5 (penalise thin-depth
  symbols harder in the stress covariance).
- `strategy/volatility.js`: STRESS_START 1.65 -> 2.8 (stress regime
  triggers later), RANGE_MEAN 0.5566 -> 0.4 (range-based vol reads higher).

## Rationale
Tilt toward the slow anchor (fair-value reversion) book, size up where
depth supports it and down where it does not, and stop de-risking on
moderate vol prints. Selected by scripted search on the public samples
with split-half consistency as part of the objective; the chosen point
sits in a flat region (see below), not on a spike.

## Local check (public samples, in-sample only)
Head Sharpe 6.700, candidate 7.343 (delta +0.643, rho 0.964), turnover
0.00336 vs head 0.00297, mean gross 0.634, doubled-cost delta +0.650.
Split-half deltas +0.686 / +0.634; quarter folds +0.639/+0.819/+0.947/
+0.368. Perturbing any single constant by +-10%/+-20% keeps delta in
[0.576, 0.662]; joint random perturbations (sigma 0.1-0.2 on all
constants) keep delta >= 0.433 (median 0.604). Samples are public-prior;
the desk check uses fresh hidden paths, so this is indicative only and
some shrinkage should be expected.
