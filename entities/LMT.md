---
ticker: LMT
name: "Lockheed Martin Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 61.88
quant_composite_score: 80.94
market_cap: 138870749382.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -43.17
s5_sv_pct: 52.63
s5_dtc: 2.57
s5_pc_vol: 1.389
s5_em_5d_pct: 3.58
s5_div: -0.114
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 2f6861a4ce1c9c3e2239079919351350e63af0618191fc99d91e68a2d4617447
---

# Lockheed Martin Corporation (LMT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 61.88 / 80.94 |
| Market Cap | $138.87B (Sweet Spot $2B-$80B: No) |
| Price | 601.16 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.685 / 0.070 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3090 / 0.2649 / 1.166 |
| Primary 0.45d Spread / OI / DTE | 23.03% / 5 / 58 |
| 25d Skew Norm / 5d Delta | -0.0214 / -0.0805 |
| 25d Call Wing (Spread / OI) | 24.00% / 0.0 |
| 25d Put Wing (Spread / OI) | 14.04% / 7.0 |
| Risk Note |  | convexity_gate: spread 23.0%; OI 5 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 34, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[GD]], [[HII]], [[NOC]], [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -43.17 | 52.63% | 2.57 | 1.3886 | 3.58% | -0.1141 | 0.0 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** LMT put/call volume ratio reached the 96th percentile of its 1-year range (1.51): put activity is unusually heavy relative to this stock's own history.
- **[medium] `sentiment_price_divergence`:** LMT sentiment reads bullish (0.52) while the share price fell 1.7% on Dec 16
- **[medium] `sentiment_price_divergence`:** LMT sentiment reads bullish (0.59) while the share price fell 1.7% on Dec 16
<!-- STAGE5_END -->
