---
ticker: LMT
name: "Lockheed Martin Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 54.93
quant_composite_score: 77.47
market_cap: 138870749382.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -12.08
s5_sv_pct: 56.51
s5_dtc: 2.57
s5_pc_vol: 1.263
s5_em_5d_pct: 3.23
s5_div: -0.109
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: fe2ad93624b212e5e9d11dd2e54b24b6ede05aa3c1e2f46a9619f1f76f9a7772
---

# Lockheed Martin Corporation (LMT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 54.93 / 77.47 |
| Market Cap | $138.87B (Sweet Spot $2B-$80B: No) |
| Price | 601.16 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.597 / 0.072 |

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

- Earnings: 2027-01-26 (days: 33, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: SHLD (7.47%), QTUM (1.48%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 10% / +5.0 |
| 10-K Corpus / Degraded | 14706 chars / No |
| Primary Risk | No evidence found. Strong backlog, raised guidance, fortress balance sheet, no dilution. |
| Tribunal Summary | Strong bull case: Record backlog $292B, raised FY guidance, F-35 upside. No dilution, churn, or margin compression. Geopolitical tailwinds support durability. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[GD]], [[HII]], [[NOC]], [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -12.08 | 56.51% | 2.57 | 1.2633 | 3.23% | -0.1087 | 0.0 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** LMT shows unusual volume drop: 453.40K vs 1.03M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `options_pc_ratio_extreme`:** LMT put/call volume ratio reached the 96th percentile of its 1-year range (1.51): put activity is unusually heavy relative to this stock's own history.
- **[medium] `sentiment_price_divergence`:** LMT sentiment reads bullish (0.52) while the share price fell 1.7% on Dec 16
<!-- STAGE5_END -->
