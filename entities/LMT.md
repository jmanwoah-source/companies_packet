---
ticker: LMT
name: "Lockheed Martin Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 49.3
quant_composite_score: 74.65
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
s5_d30: -22.14
s5_sv_pct: 55.48
s5_dtc: 3.21
s5_pc_vol: 0.463
s5_em_5d_pct: 4.4
s5_div: -0.124
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 52bbcc157f1610985bf0c44cf17a293bec30eedf7f2ae028bae79e7fdd75a879
---

# Lockheed Martin Corporation (LMT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 49.30 / 74.65 |
| Market Cap | $144.33B (Sweet Spot $2B-$80B: No) |
| Price | 624.79 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.597 / 0.138 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2997 / 0.2379 / 1.260 |
| Primary 0.45d Spread / OI / DTE | 14.52% / 10 / 50 |
| 25d Skew Norm / 5d Delta | 0.0541 / N/A |
| 25d Call Wing (Spread / OI) | 47.12% / 32.0 |
| 25d Put Wing (Spread / OI) | 19.13% / 7.0 |
| Risk Note |  | convexity_gate: OI 10 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 26, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GD]], [[HII]], [[NOC]], [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -22.14 | 55.48% | 3.21 | 0.463 | 4.4% | -0.1237 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LHX]]

### PRO Anomalies
- **[high] `volume_drop_anomaly`:** LMT shows unusual volume drop: 212.35K vs 961.87K average (0.2x normal), indicating decreased interest or consolidation phase
- **[medium] `volume_drop_anomaly`:** LMT shows unusual volume drop: 453.40K vs 1.03M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `options_pc_ratio_extreme`:** LMT put/call volume ratio reached the 96th percentile of its 1-year range (1.51): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
