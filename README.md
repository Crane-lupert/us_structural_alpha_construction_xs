# us_structural_alpha_construction_xs (D11)

Replication of Berkin & Wang (2026) *Journal of Beta Investment Strategies* "The Incredible Structural Alpha" — US equities cross-section size×value portfolio formation with 4-metric composite value, momentum screen, and quarterly rebalance.

## Status

Phase 0 entry — bootstrapped 2026-06-08. LAUNCH-with-tag (Rule 9 P(fail) 30-40% bracket).

## Quick links

- SoT (governance + autopilot): `<internal>/meta-harness/audits/2026-06-08-D11-*.md`
- Spec: [`SPEC.md`](SPEC.md)
- CLAUDE.md: [`CLAUDE.md`](CLAUDE.md)

## Hypothesis

Structural construction step (size×value extremes + 4-metric composite + momentum screen + quarterly rebalance + cheap-for-reason exclusion) restores SMB premium 0.17%/mo → 0.37-0.44%/mo, distinct from FF93 standard SMB. Phase 0 tests anchor's anti-decay claim via 2020-2023 sub-period OOS.

## HARD KILL gates (D11-11)

- **(a)** Lock F clean + WRDS dump §B path (crsp_a_stock.dsf_v2 + comp_na_daily_all.funda REAL)
- **(b)** Bonferroni-12 cells ≥ 3/12 |t| > 2.78
- **(c)** Net Sharpe post-10bps ≥ 0.30
- **(d)** Anchor faithfulness ≥ SUBSTANTIAL (Scenario 4 monthly structural SMB replicates 0.37%/mo within ±0.10pp)

## Anchor

Berkin, A. & Wang, C. (2026 Spring). "The Incredible Structural Alpha." *Journal of Beta Investment Strategies* 17(1):36. PMR / IIJ. Bridgeway Capital Management.

- Permalink: https://www.pm-research.com/content/iijindinv/17/1/36
- Preprint PDF: https://bridgeway.com/wp-content/uploads/2024/01/Incredible-Structural-Alpha-by-Bridgeway.pdf
- Perspective: https://bridgeway.com/perspectives/the-incredible-structural-alpha/

## Layer-distinct from DAOM

DAOM = signal generation layer (operator combinations on raw factor signal column). D11 = portfolio formation layer (size cutoff + value metric mix + momentum screen + rebalance frequency). Orthogonal pipeline steps, composable in future portfolios.
