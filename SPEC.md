# D11 Launch SPEC — us_structural_alpha_construction_xs

**Bootstrapped**: 2026-06-08
**ID**: D11
**Form**: alpha-research, replication-form
**Anchor**: Berkin, A. & Wang, C. (2026 Spring) "The Incredible Structural Alpha" *Journal of Beta Investment Strategies* (PMR / IIJ) Vol 17 Issue 1 p36
**Repo target**: `D:/vscode/us_structural_alpha_construction_xs/`
**Pre-bootstrap review SoT**: `D:/vscode/meta-harness/audits/2026-06-08-D11-berkin-wang-bootstrap-review.md`
**Autopilot prompt SoT**: `D:/vscode/meta-harness/audits/2026-06-08-D11-autopilot-prompt.txt`

## §0 Mission + Metadata

### §0.1 One-line
Replicate Berkin & Wang 2026 JBIS structural SMB+HML construction (5×5 grid + 4-metric composite value + momentum screen + quarterly rebalance + cheap-for-reason exclusion) and validate whether the structural construction step yields persistent net-of-cost alpha distinct from the standard FF93 baseline.

### §0.2 Project type
Alpha-research, replication-form, single LIVE-sleeve deliverable. Optional paper-practical (replication note) at Phase 0 close.

### §0.3 HARD KILL gates (D11-11 typed sub-gates, graduated 3-tier per `templates/reference-validation-checklist.md` §4.18)

- **D11-11(a) Lock F + data path**: `bash scripts/audit-pipeline-determinism.sh` clean + WRDS dump §B path crsp_a_stock.dsf_v2 + comp_na_daily_all.funda present + Lock F §8 grep zero anti-pattern. **Binary** (clean / fire).
  - WRDS = E:/wrds-data-courier/output/dump/ local files ONLY (no wrds.Connection per Rule 6); LLM = $0 (no LLM step Phase 0 per Rule 6).
  - External-data §B classification: anchor uses CRSP+Compustat (WRDS-subscribed); our path = WRDS dump §B same-tier (Rule 12 SAME-CLASS, no substitute required).
  - External-API reachability: N/A (no external web call Phase 0; Rule 7 N/A).
- **D11-11(b) Bonferroni-12 ≥ 3/12 cells |t| > 2.78**:
  - PASS ≥ 3 cells, BORDERLINE 2 cells, KILL ≤ 1 cell.
  - Cells = 3 value combo (B/M only / 4-metric composite / IC-weighted) × 2 rebalance (quarterly / monthly) × 2 momentum-screen (off / on) = 12.
- **D11-11(c) Net Sharpe ≥ 0.30** post-10bps round-trip:
  - PASS ≥ 0.30, BORDERLINE 0.21-0.29, KILL < 0.21 (graduated 0.7× floor).
- **D11-11(d) Anchor faithfulness SUBSTANTIAL via Phase 0 close**:
  - Scenario 4 monthly structural SMB replicates 0.37%/mo target within ±0.10pp.
  - PASS within ±0.10, BORDERLINE ±0.10-0.20, KILL > ±0.20 absolute deviation.

### §0.4 Bayesian prior + risks + LDS verdict

**Pre-launch P(fail at §0.3 HARD KILL combined)** ≈ **30-40%** based on `data/wrds-dump-usability-snapshot.md` §B (data SAFE) + anchor strong headline (Scenario 3 alpha t = 5.96) + LDS Axis 5/7 BORDERLINE concerns (cost regime + post-pub forward value).

**Rule 9 verdict**: P(fail) in 30-50% bracket → **LAUNCH-with-tag** (autopilot header WARNING 1줄 추가).

### §0.4.LDS — P7 LDS Verdict (per `templates/live-deployability-score-gate.md`)

**Total**: **4/7 PASS** = **BORDERLINE**
- Axis 1 (Signal frequency): PASS strict (12/yr monthly mark-to-market) / BORDERLINE if quarterly anchor (4/yr signal recompute)
- Axis 2 (Alpha decay): BORDERLINE (anchor anti-decay claim; sub-period 2020-2023 test pending)
- Axis 3 (Daily/intraday match): PASS (daily CRSP sufficient)
- Axis 4 (Cohort + concentration): PASS (S1V5 cell ≥100 firms diverse SIC)
- Axis 5 (Cost regime realistic): BORDERLINE (small-cap deep-value bid-ask 5-15bps vs 10bps assumed)
- Axis 6 (Regulatory stability): PASS
- Axis 7 (Post-publication forward value): BORDERLINE (MOST UNCERTAIN; anchor itself argues factors faded → his structural fix is anti-decay claim; Phase 0 sub-period test required)

**Action**: LAUNCH-with-tag (paper-practical primary OK + LIVE sleeve LAUNCH-with-tag); autopilot header "P7 LDS BORDERLINE 4/7 — axes 1/2/5/7 cumulative downside watch" 1줄.

**Risks**:
1. Sub-period 2020-2023 decay — if structural alpha fades post-publication, FROZEN-TWO-LAYER expected.
2. Realized cost > 15bps small-cap deep-value — pushes net Sharpe < 0.30, FROZEN-TWO-LAYER.
3. Methodology divergence from anchor (Step 0 PDF deep-read may reveal e.g. value breakpoint NOT NYSE-only, or value-metric winsorize ≠ 1%/99%) — if not caught, D11-11(d) deviation > ±0.20 → ABANDONED.
4. Compustat funda Pattern A as-of leak (datadate vs rdq) — manifest entry comp.fundq rdq +32d binding for quarterly; FF93 annual convention = datadate + 6 months publication lag.

## §1 Anchor + Prior art

### §1.1 Primary anchor

Berkin & Wang 2026 JBIS — "The Incredible Structural Alpha"
- Headline: standard SMB 0.17%/mo (1963-2023, FF93 baseline) → structural SMB 0.37%/mo → with "cheap-for-reason" exclusion 0.44%/mo
- Scenario 3 alpha (vs FF-Carhart 4-factor) t-stat: 5.96 (vs Scenario 1 baseline t = 4.54)
- 4 scenarios = 4 levers (size+value extremes / timely data + rebalancing / momentum screen / 4-metric composite value)
- Sample 1963-07 to 2023-06, 60-year monthly panel
- Sources: PMR permalink + Bridgeway preprint Jan 2024 PDF + Morningstar AU + Substack (all P8 VERIFIED)

### §1.X Anchor methodology faithfulness verdict

**Tier**: **SUBSTANTIAL** (5/6 YES + 1 PARTIAL)

**6-item checklist** (per `templates/anchor-methodology-faithfulness-gate.md` §2):
1. Anchor identification step (5×5 grid + smallest-deep-value + 4 scenarios) explicit in §11 Bonferroni-12 grid? **YES**
2. Sample restrictions matched (NYSE+NASDAQ+AMEX + CRSP + positive book + 1963-07 to 2023-06)? **YES**
3. DV class same (monthly return of size×value sorted portfolio)? **YES**
4. Control set inherited (FF-Carhart 4-factor)? **YES**
5. Robustness program inherited? **PARTIAL** (anchor reports sub-period + alternative sample; we extend with OOS rolling + DSR + Lock C sign pre-reg + Bonferroni-12)
6. Data-source class match (anchor CRSP+Compustat WRDS-subscribed; our path WRDS dump §B same-tier)? **YES**

**Divergence rationale (Item 5 PARTIAL)**: Robustness extension is enhancement-direction (adds rigor), not removal-direction. SUBSTANTIAL faithfulness verdict preserved.

### §1.2 Layer-distinct sister projects

- **DAOM** (`derived_alpha_operator_methodology_xs`, 2026-06-07 launch): operates on **signal generation step** (operator combinations on factor's raw signal column). D11 = **portfolio formation step** (size cutoff + value metric mix + momentum screen + rebalance frequency). Two orthogonal layers in factor pipeline. Composable in future portfolios.
- **β factor-zoo-decay** (paper-practical, reports/papers/): decay measurement framework reusable for D11 sub-period 2020-2023 OOS validation (Step 7a + LDS Axis 7).

## §6 Distinct value-add (vs prior portfolio)

D11 = **first portfolio in our pool to test construction-step ≠ signal-step alpha attribution distinction**:

| Pipeline layer | Layer represents | Existing portfolio | D11 contribution |
|---|---|---|---|
| 1. Raw data (CRSP + Compustat) | Universe + filings | shared infrastructure | Reuses shared infrastructure |
| 2. Signal generation | Operator on raw column (e.g., B/M, momentum) | DAOM | D11 inherits canonical signals; does NOT touch this layer |
| 3. **Portfolio formation** | Quantile cutoffs, screens, rebalance freq | **D11 tests this layer** | New |
| 4. Cost / execution | Bid-ask, market impact, lending revenue | TBD | D11 stresses realistic cost via Axis 5 sensitivity |

**Distinct value-add explicit (Section D no-overlap argument)**:
- vs DAOM: layer different (DAOM = signal-generation; D11 = portfolio-formation). Composable.
- vs Asness-Frazzini 2013 "Devil in HML's Details": Asness-Frazzini = HML sub-form (timely vs untimely book-to-price). D11 = both SMB + HML + their interaction + momentum screen.
- vs β decay: β measures, D11 tests anti-decay claim of structural construction.

## §11 Bonferroni-12 cell grid

Lock C pre-reg cells:

| # | Value combo | Rebalance | Momentum screen | Expected sign | Anchor scenario |
|---|---|---|---|---|---|
| 1 | B/M only | annual | OFF | POS (0.17/mo target) | Scenario 1 baseline |
| 2 | B/M only | quarterly | OFF | POS | Scenario 2 +2.5%/yr alpha increase |
| 3 | B/M only | monthly | OFF | POS | extension |
| 4 | B/M only | quarterly | ON | POS (~0.37/mo target) | Scenario 3 momentum-screen |
| 5 | B/M only | monthly | ON | POS | extension |
| 6 | 4-metric composite | annual | OFF | POS | extension |
| 7 | 4-metric composite | quarterly | OFF | POS | extension |
| 8 | 4-metric composite | monthly | OFF | POS | extension |
| 9 | 4-metric composite | quarterly | ON | POS (~0.37/mo) | **Scenario 4 headline** |
| 10 | 4-metric composite | monthly | ON | POS | extension |
| 11 | IC-weighted | quarterly | ON | POS | sensitivity |
| 12 | IC-weighted | monthly | ON | POS | sensitivity |

**Bonferroni threshold**: |t| > 2.78 (= Φ⁻¹(1 - 0.05/12/2))
**PASS** = ≥ 3/12 cells fire (D11-11(b))
**BORDERLINE** = 2/12
**KILL** = ≤ 1/12

**Counter-narrative alt-H pre-reg** (Lock C sub-placebo):
- Sub-placebo 1: shift signal +1 quarter → alpha disappears (no look-ahead)
- Sub-placebo 2: median split size → alpha disappears (extreme cutoff is the source)
- Sub-placebo 3: post-2010 sub-period → alpha persists (LDS Axis 7 test)
- Sub-placebo 4: random sign flip on 1 of 4 value metrics → alpha disappears

## §0.5 Lock 숫자 registry

| Lock # | Value | Source |
|---|---|---|
| Sample period | 1963-07-01 to 2023-06-30 (60yr) | Anchor verbatim |
| Universe | NYSE+NASDAQ+AMEX, CRSP share code 10/11, positive book | Anchor + FF93 |
| Size breakpoint | NYSE-only quintile | FF93 convention |
| Value breakpoint | NYSE-only quintile | FF93 convention (Step 0 PDF will verify) |
| Value metric default | equal-weight cross-sectional z-score composite of B/M + S/P + E/P + CF/P | Anchor Scenario 4 |
| Value winsorize | 1% / 99% (defensible default; Step 0 verify) | Default |
| Momentum screen | exclude bottom quintile 12-1 momentum | Anchor Scenario 3 |
| Rebalance default | quarterly | Anchor Scenario 2+ |
| Bonferroni cells | 12 | §11 |
| Bonferroni threshold | 2.78 | Φ⁻¹(1 - 0.025/12) |
| Cost (round-trip) | 10 bps | LDS Axis 5 base |
| Net Sharpe floor | 0.30 PASS / 0.21 KILL | D11-11(c) graduated |
| Replication tolerance | ±0.10pp PASS / ±0.20pp KILL | D11-11(d) graduated |

## §5 Bootstrap manifest

Per `templates/launch-bootstrap-protocol.md` Rule 11:
- `.claude/settings.json` = `templates/external-repo-claude-settings.template.json` drop-in copy
- `.claude/hooks/asof-drift-check.py` = `templates/asof-drift-check-hook.py` copy
- `_vendored/asof.py` + `_vendored/asof_manifest/` via `python scripts/asof-vendored/sync.py D:/vscode/us_structural_alpha_construction_xs`
- `CLAUDE.md` Source-of-truth line: `D:/vscode/meta-harness/audits/2026-06-08-D11-autopilot-prompt.txt`
- External audits/ = redirect stub only

## §9 Estimated Phase 0 duration + cost

- **Duration**: 5-7 days
- **LLM spend**: $0 (pure replication; no LLM step in Phase 0)
- **Compute**: WRDS dump CSV load + 60-year monthly panel + 12-cell Bonferroni = single-machine pandas, no cluster needed
- **Data ingest**: ~10 GB (crsp_a_stock.dsf_v2 4.42 GB + supporting CRSP MSF/MSENAMES/MSEDELIST + comp_na_daily_all.funda 295 MB)

## §99 Cross-reference

- Pre-bootstrap review: `audits/2026-06-08-D11-berkin-wang-bootstrap-review.md`
- Autopilot prompt: `audits/2026-06-08-D11-autopilot-prompt.txt`
- Anchor PMR: https://www.pm-research.com/content/iijindinv/17/1/36
- Anchor PDF (Bridgeway preprint): https://bridgeway.com/wp-content/uploads/2024/01/Incredible-Structural-Alpha-by-Bridgeway.pdf
- Anchor perspective: https://bridgeway.com/perspectives/the-incredible-structural-alpha/
- LDS template: `templates/live-deployability-score-gate.md`
- Anchor-faithfulness gate: `templates/anchor-methodology-faithfulness-gate.md`
- Rule 9 P(fail) gate: `templates/launch-bootstrap-protocol.md` Rule 9
- Rule 10 CRSP-uniform sample: `templates/launch-bootstrap-protocol.md` Rule 10
- Rule 12 external-data classification: `templates/launch-bootstrap-protocol.md` Rule 12 (N/A here, all WRDS same-tier)
- WRDS dump snapshot §B: `data/wrds-dump-usability-snapshot.md`
- Sister DAOM: `audits/2026-06-07-C-operator-methodology-bootstrap-review.md`

**End of launch SPEC.**
