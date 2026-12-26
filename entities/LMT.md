---
ticker: LMT
name: "Lockheed Martin Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 44.27
quant_composite_score: 72.14
market_cap: 144329389026.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -18.77
s5_sv_pct: 40.87
s5_dtc: 3.21
s5_pc_vol: 0.967
s5_em_5d_pct: 3.23
s5_div: -0.162
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: badd779730fff8d098ca000db1fe32e7cdb74e7c99375031c34880a900645635
---

# Lockheed Martin Corporation (LMT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 44.27 / 72.14 |
| Market Cap | $144.33B (Sweet Spot $2B-$80B: No) |
| Price | 624.79 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.549 / 0.145 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2949 / 0.2531 / 1.165 |
| Primary 0.45d Spread / OI / DTE | 13.45% / 20 / 57 |
| 25d Skew Norm / 5d Delta | 0.0461 / -0.0130 |
| 25d Call Wing (Spread / OI) | 35.79% / 1.0 |
| 25d Put Wing (Spread / OI) | 13.56% / 1.0 |
| Risk Note |  | convexity_gate: OI 20 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 31, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: SHLD (7.51%), QTUM (1.12%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 10% / +5.0 |
| 10-K Corpus / Degraded | 14706 chars / No |
| Primary Risk | No evidence found. Strong backlog, raised guidance, fortress balance sheet, no dilution. |
| Tribunal Summary | Strong bull case: Record backlog $292B, raised FY guidance, F-35 upside. No dilution, churn, or margin compression. Geopolitical tailwinds support durability. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[GD]], [[HII]], [[NOC]], [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.77 | 40.87% | 3.21 | 0.9668 | 3.23% | -0.1617 | 0.0 |

### PRO Anomalies
- **[high] `volume_drop_anomaly`:** LMT shows unusual volume drop: 212.35K vs 961.87K average (0.2x normal), indicating decreased interest or consolidation phase
- **[medium] `volume_drop_anomaly`:** LMT shows unusual volume drop: 453.40K vs 1.03M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `options_pc_ratio_extreme`:** LMT put/call volume ratio reached the 96th percentile of its 1-year range (1.51): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
