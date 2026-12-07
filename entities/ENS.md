---
ticker: ENS
name: "EnerSys"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 83.8
quant_composite_score: 91.9
market_cap: 4882143352.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 69.77
s5_dtc: 3.36
s5_pc_vol: 0.364
s5_em_5d_pct: 6.32
s5_div: 0.25
s5_wc_mat: 0.945
s5_updated: "2026-12-07"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 0aea0b8f4afe299c99bf10543d1443c159a51916d387b5156382549305117770
---

# EnerSys (ENS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 83.80 / 91.90 |
| Market Cap | $4.88B (Sweet Spot $2B-$80B: Yes) |
| Price | 137.19 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 1.115 / 0.083 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4462 / 0.4888 / 0.913 |
| Primary 0.45d Spread / OI / DTE | 13.33% / 5 / 39 |
| 25d Skew Norm / 5d Delta | 0.1744 / 0.0815 |
| 25d Call Wing (Spread / OI) | 104.76% / 17.0 |
| 25d Put Wing (Spread / OI) | 52.94% / 3.0 |
| Risk Note |  | convexity_gate: OI 5 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.02%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | No bull traps found. Strong financials (AltmanZ 4.51, P-F 8/9). Risks are macro (weather) and regulatory, not structural or operational failures. |
| Tribunal Summary | CALL thesis supported by fortress balance sheet and strong fundamentals. Primary risks are external (weather/climate) rather than internal operational failures. No dilution or customer concentration red flags. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 69.77% | 3.36 | 0.3636 | 6.32% | 0.2498 | 0.945 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** ENS 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `analyst_target_divergence`:** Analyst mean target $231.98 was 69% above ENS's recorded price of $137.19 (4 analysts)
- **[medium] `options_skew_extreme`:** ENS 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.

### SEC Item 1A Risk Diff (10-Q 2026-11-12, mat=0.945)
- [MODIFIED] Risk Factors in our 2026 Annual Report and our Quarterly Report on Form 10-Q for the period ended July 5, 2026, which could materially affect our business, financial condition or future results. We ma
<!-- STAGE5_END -->
