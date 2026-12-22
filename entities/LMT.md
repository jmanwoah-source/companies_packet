---
ticker: LMT
name: "Lockheed Martin Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 61.88
quant_composite_score: 80.94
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
s5_d30: -10.05
s5_sv_pct: 65.63
s5_dtc: 2.57
s5_pc_vol: 1.509
s5_em_5d_pct: 3.71
s5_div: -0.057
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: c24e219156e7da4409cc357674081e7dc7457845d3e7cf72f4f01ad6618dcc9a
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
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.685 / 0.070 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3171 / 0.2657 / 1.194 |
| Primary 0.45d Spread / OI / DTE | 14.29% / 2 / 59 |
| 25d Skew Norm / 5d Delta | 0.0066 / -0.0469 |
| 25d Call Wing (Spread / OI) | 16.36% / 4.0 |
| 25d Put Wing (Spread / OI) | 13.70% / 1.0 |
| Risk Note |  | convexity_gate: OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 35, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[GD]], [[HII]], [[NOC]], [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.05 | 65.63% | 2.57 | 1.5091 | 3.71% | -0.0573 | 0.0 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** LMT put/call volume ratio reached the 96th percentile of its 1-year range (1.51): put activity is unusually heavy relative to this stock's own history.
- **[medium] `sentiment_price_divergence`:** LMT sentiment reads bullish (0.52) while the share price fell 1.7% on Dec 16
- **[medium] `sentiment_price_divergence`:** LMT sentiment reads bullish (0.59) while the share price fell 1.7% on Dec 16
<!-- STAGE5_END -->
