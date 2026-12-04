---
ticker: LDOS
name: "Leidos Holdings, Inc."
pillar: DEFENSE
tier: EMERGING_EDGE
net_score: 85.96
quant_composite_score: 92.98
market_cap: 16076501100.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.92
s5_sv_pct: 46.74
s5_dtc: 2.64
s5_pc_vol: 0.179
s5_em_5d_pct: 5.09
s5_div: -0.068
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_convexity
- signal/retail_crowded
wiki_state_hash: 1214f994b3ecc1c8903ad9fd3e659e964616fe69032f4446f0469cfed03f95e7
---

# Leidos Holdings, Inc. (LDOS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 85.96 / 92.98 |
| Market Cap | $16.08B (Sweet Spot $2B-$80B: Yes) |
| Price | 131.78 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 1.121 / 0.023 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: SHLD (2.68%), JEDI (1.34%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-02 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 13984 chars / No |
| Primary Risk | FCF down 30% YoY signals margin pressure; VA contract outcome is binary risk with draft RFP uncertainty. |
| Tribunal Summary | Strong book-to-bill (1.2x) and fortress balance sheet (AltmanZ 3.15) support the call thesis. However, the 30% FCF decline and pending VA contract RFP introduce margin and binary execution risks that temper the bullish conviction for a 30-60 DTE horizon. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CACI]], [[LHX]], [[PSN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.92 | 46.74% | 2.64 | 0.1791 | 5.09% | -0.0676 | 0.0 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** LDOS put/call volume ratio fell to the 5th percentile of its 1-year range (0.08): call activity is unusually dominant relative to this stock's own history.
- **[medium] `sentiment_price_divergence`:** LDOS sentiment reads bullish (0.90) while the share price fell 0.8% on Dec 1
- **[medium] `sentiment_price_divergence`:** LDOS sentiment reads bullish (0.88) while the share price fell 0.8% on Dec 1

### Active Narratives
- BofA Downgrades Leidos Holdings Amidst Healthcare Challenges *(sent=-0.7142857142857143)*
- Chip Stocks Rally Premarket, Cathie Wood Trims AMD Holding *(sent=0.5714285714285714)*
<!-- STAGE5_END -->
