# us_structural_alpha_construction_xs — D11

**ID**: D11 — Structural Alpha portfolio formation replication (size-value extremes + 4-metric composite + momentum screen)
**Status**: Phase 0 entry (bootstrapped 2026-06-08)
**Anchor classification**: SUBSTANTIAL 5/6 via Berkin & Wang 2026 *Journal of Beta Investment Strategies* (PMR / IIJ) "The Incredible Structural Alpha" — Vol 17 Issue 1 p36; Bridgeway Capital Management
**Bayesian prior LAYER A LOCKED**: ~25-35% (SUBSTANTIAL anchor + LDS 4/7 BORDERLINE)
**Phase 0 duration**: 5-7 days, $0 LLM (pure replication, no LLM step)
**Rule 9 verdict**: LAUNCH-with-tag (P(HARD KILL fire) ~30-40%; 30-50% bracket = WARNING)

## Source-of-truth pointers

- **Pre-bootstrap review (THE SoT)**: `<internal>/meta-harness/audits/2026-06-08-D11-berkin-wang-bootstrap-review.md`
- **Autopilot prompt SoT**: `<internal>/meta-harness/audits/2026-06-08-D11-autopilot-prompt.txt`
- **Launch SPEC SoT**: `<internal>/meta-harness/audits/2026-06-08-D11-launch-spec.md`
- **Source brainstorm**: iter 9 영역 1 (alpha 후보) sub-agent verify 2026-06-08

## CRITICAL — Layer-distinct from DAOM (사용자 결정 2026-06-08)

D11 = **portfolio formation step** (size cutoff + value metric mix + momentum screen + rebalance frequency)
DAOM = **signal generation step** (operator combinations on factor's raw signal column)

두 layer 는 factor pipeline 안에서 orthogonal — composable in future portfolios but **NOT overlapping**.

## Operational guardrails (P1 anti-pattern only)

### Strict 3 binary anti-pattern (KILL)
1. **Lock F US-data deterministic violation** → KILL
2. **Lock C pre-reg sign / 4-construction-parameter post-hoc change** → KILL
3. **Data-validity HARD KILL** (graduated 3-tier per `templates/reference-validation-checklist.md` §4.18):
   - **D11-11(a)** Lock F clean + WRDS dump §B path: `crsp_a_stock.dsf_v2` 4.42 GB REAL + `comp_na_daily_all.funda` 295 MB REAL → binary clean / fire
   - **D11-11(b)** Bonferroni-12 cells ≥ 3/12 |t| > 2.78 (3 value combo × 2 rebalance × 2 momentum-screen): PASS ≥ 3 / BORDERLINE 2 / KILL ≤ 1
   - **D11-11(c)** Net Sharpe post-10bps ≥ 0.30: PASS / BORDERLINE 0.21-0.29 / KILL < 0.21
   - **D11-11(d)** Anchor faithfulness Phase 0 close ≥ SUBSTANTIAL (Scenario 4 monthly structural SMB replicates 0.37%/mo within ±0.10pp): PASS / BORDERLINE ±0.10-0.20 / KILL > ±0.20

### Advisory floor (자유도 보존)
- 4 construction parameter Step 0 PDF deep-read verify before Lock C commit
- Defensible defaults (smallest decile / 4-metric equal-weight z-score / momentum bottom-quintile exclude / quarterly rebalance / NYSE-only breakpoint / 1%-99% winsorize)
- 12-cell Bonferroni grid `templates/launch-bootstrap-protocol.md` Rule 10 CRSP-uniform sample

## 4-layer governance (mandatory)

### (a) WRDS access — local dump path only (Rule 6)
- `<wrds-dump>/output/dump/` files only
- 사용 schemas: `crsp_a_stock.dsf_v2` 4.42 GB REAL (daily returns) + `comp_na_daily_all.funda` 295 MB REAL (Book/Earnings/Sales/CashFlow) + CRSP MSF/MSENAMES/MSEDELIST supporting

### (b) LLM call — portfolio-coordination only (Rule 6)
- Phase 0 = $0 LLM (pure replication; no LLM step)
- Phase 1+ optional Strategy D 거의 없음 (replication form)

### (c) External-API reachability (Rule 7)
- N/A Phase 0 (WRDS dump only)

### (d) As-of date semantics (Rule 8 vendored asof)
- `from _vendored.asof import load_panel_with_asof, asof_shift, assert_no_lookahead, check_drift`
- Compustat `funda` Pattern A: `rdq` SAFE, `datadate` UNSAFE; FF93 annual convention = `datadate + 6 months publication lag`
- CRSP daily return sort-before-drop_duplicates strict (Lock F §8 grep)

## Skills imported

@<internal>/meta-harness/skills/karpathy-guidelines/SKILL.md
@<internal>/meta-harness/skills/abandon-criteria/SKILL.md
@<internal>/meta-harness/skills/drift-watchdog/SKILL.md
@<internal>/meta-harness/skills/protected-long-task/SKILL.md
@<internal>/meta-harness/skills/inter-repo-autonomy/SKILL.md
@<internal>/meta-harness/skills/repo-autonomy-overnight/SKILL.md

## §0.4 Risks + Distinct value-add

### Distinct value-add (vs DAOM + β + Asness-Frazzini)
1. **Portfolio formation layer** (vs DAOM signal generation layer) — orthogonal pipeline step
2. **5×5 grid extremes + 4-metric composite + momentum screen + quarterly rebalance** combined construction — first XS portfolio in our pool to test construction-step ≠ signal-step alpha attribution
3. **Anti-decay claim test** — anchor argues factor zoo dissipation is mismeasurement; structural construction restores premium. Phase 0 sub-period 2020-2023 OOS = direct test of anchor's anti-decay thesis (LDS Axis 7).

### 4 critical risks
1. **Sub-period 2020-2023 decay** (LDS Axis 7) — if structural alpha fades post-publication, FROZEN-TWO-LAYER expected (β2/F1/X1/X2/M1/D-q2.2/F6/V1/U32 family).
2. **Realized cost > 15bps small-cap deep-value** (LDS Axis 5) — pushes net Sharpe < 0.30 → ABANDONED via D11-11(c).
3. **Step 0 PDF deep-read methodology divergence** — value breakpoint NOT NYSE-only or winsorize ≠ 1%-99% → D11-11(d) replication deviation > ±0.20pp.
4. **Compustat funda Pattern A as-of leak** (Rule 8) — if `datadate` used without 6-month lag, look-ahead bias inflates alpha; vendored asof manifest enforces `rdq +32d` for quarterly.

### Y1 anomaly framing (NOT applicable)
D11 = classical equity factor + WRDS subscribed data + replication form. §1.5.10 alt-data sunset rule NOT applicable.

## Probe-repo-local-only lock
- Phase 0 probe 실행 = 본 repo session 만; meta-harness 직접 실행 금지

## Public push gate
- `gh push` / `git push` 금지 (settings.json deny)

## Cross-reference
- `<internal>/meta-harness/CLAUDE.md` — governance hub
- `<internal>/meta-harness/docs/portfolio-research-rules.md` §1.5 + §1.5.8 LDS + §1.5.9 P8
- `<internal>/meta-harness/templates/launch-bootstrap-protocol.md` Rules 1-12
- `<internal>/meta-harness/templates/live-deployability-score-gate.md` P7
- `<internal>/meta-harness/templates/anchor-methodology-faithfulness-gate.md` 6-item gate
- `<internal>/meta-harness/audits/2026-06-08-D11-berkin-wang-bootstrap-review.md` SoT review
- Layer-distinct sister: DAOM `derived_alpha_operator_methodology_xs` (signal generation layer)

**End of CLAUDE.md (≤200 lines).**
