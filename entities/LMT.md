---
ticker: LMT
name: "Lockheed Martin Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 48.82
quant_composite_score: 74.41
market_cap: 144329389026.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -22.46
s5_sv_pct: 43.79
s5_dtc: 3.21
s5_pc_vol: 0.356
s5_em_5d_pct: 4.19
s5_div: -0.152
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: fc08f7e30916abd51bb05d5b2e8c99e08c6b8a4192ac274e158174b695326c10
---

# Lockheed Martin Corporation (LMT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 48.82 / 74.41 |
| Market Cap | $144.33B (Sweet Spot $2B-$80B: No) |
| Price | 624.79 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.597 / 0.143 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3055 / 0.2426 / 1.259 |
| Primary 0.45d Spread / OI / DTE | 21.67% / 20 / 52 |
| 25d Skew Norm / 5d Delta | -0.0049 / -0.0510 |
| 25d Call Wing (Spread / OI) | 47.89% / 5.0 |
| 25d Put Wing (Spread / OI) | 35.59% / 4.0 |
| Risk Note |  | convexity_gate: spread 21.7%; OI 20 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 28, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GD]], [[HII]], [[NOC]], [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -22.46 | 43.79% | 3.21 | 0.3558 | 4.19% | -0.1516 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LHX]]

### PRO Anomalies
- **[high] `volume_drop_anomaly`:** LMT shows unusual volume drop: 212.35K vs 961.87K average (0.2x normal), indicating decreased interest or consolidation phase
- **[medium] `volume_drop_anomaly`:** LMT shows unusual volume drop: 453.40K vs 1.03M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `options_pc_ratio_extreme`:** LMT put/call volume ratio reached the 96th percentile of its 1-year range (1.51): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
