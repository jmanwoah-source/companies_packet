---
ticker: LMT
name: "Lockheed Martin Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 45.61
quant_composite_score: 72.81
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
s5_d30: -48.55
s5_sv_pct: 40.87
s5_dtc: 3.21
s5_pc_vol: 0.967
s5_em_5d_pct: 3.23
s5_div: -0.219
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 5e12a11cdeebac4b2825caf40bd0193479a919c1add0dcf9333262124f52f608
---

# Lockheed Martin Corporation (LMT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 45.61 / 72.81 |
| Market Cap | $144.33B (Sweet Spot $2B-$80B: No) |
| Price | 624.79 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.601 / 0.182 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3109 / 0.2444 / 1.272 |
| Primary 0.45d Spread / OI / DTE | 24.73% / 20 / 53 |
| 25d Skew Norm / 5d Delta | 0.0280 / 0.0494 |
| 25d Call Wing (Spread / OI) | 30.93% / 5.0 |
| 25d Put Wing (Spread / OI) | 36.36% / 1.0 |
| Risk Note |  | convexity_gate: spread 24.7%; OI 20 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 29, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[GD]], [[HII]], [[NOC]], [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -48.55 | 40.87% | 3.21 | 0.9668 | 3.23% | -0.2188 | 0.0 |

### PRO Anomalies
- **[high] `volume_drop_anomaly`:** LMT shows unusual volume drop: 212.35K vs 961.87K average (0.2x normal), indicating decreased interest or consolidation phase
- **[medium] `volume_drop_anomaly`:** LMT shows unusual volume drop: 453.40K vs 1.03M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `options_pc_ratio_extreme`:** LMT put/call volume ratio reached the 96th percentile of its 1-year range (1.51): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
