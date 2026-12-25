# Anchor tilt with wider no-trade bands

## Change
Five constant changes against the current head, no new code:
- `strategy/index.js`: ANCHOR_W 0.35 -> 0.65 (weight the anchor book more
  heavily against the primary book), RAW_HEAD_W 0.5 -> 1 (full raw-head
  reference in the challenger blend), QP_CAP 1.0 -> 1.3 (let the daily QP
  books reach their gross before normalisation).
- `strategy/execution.js`: BAND 1.4 -> 3 (wider cost-scaled no-trade band).
- `strategy/challenger.js`: BAND_BASE 0.024 -> 0.032 (wider adaptive
  deadband).

## Rationale
The anchor book carries the slow fair-value reversion; tilting toward it and
trading less on small target changes cuts cost drag while keeping gross and
turnover near the head's, so the book stays highly correlated with the head
and the gain should survive doubled costs.

## Local check (public samples, in-sample only)
Head Sharpe 6.700, candidate 7.035 (delta +0.335, rho 0.996), turnover
0.00295 vs head 0.00297, mean gross 0.556, doubled-cost delta +0.346.
Split-half deltas +0.30 / +0.38. Samples are public-prior; the desk check
uses fresh hidden paths, so this is indicative only.
