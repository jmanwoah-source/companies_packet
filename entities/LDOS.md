---
ticker: LDOS
name: "Leidos Holdings, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 78.08
quant_composite_score: 89.04
market_cap: 17161036650.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -6.19
s5_sv_pct: 53.96
s5_dtc: 2.64
s5_pc_vol: 0.369
s5_em_5d_pct: 4.88
s5_div: 0.295
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: ec35d607e30b9e1e5b4e9403f40b532ccb9a00a9a0f3af265dc5d133ff74cfa2
---

# Leidos Holdings, Inc. (LDOS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 78.08 / 89.04 |
| Market Cap | $17.16B (Sweet Spot $2B-$80B: Yes) |
| Price | 140.67 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.052 / 0.162 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3643 / 0.3599 / 1.012 |
| Primary 0.45d Spread / OI / DTE | 43.48% / 182 / 39 |
| 25d Skew Norm / 5d Delta | 0.0162 / 0.0700 |
| 25d Call Wing (Spread / OI) | 54.87% / 221.0 |
| 25d Put Wing (Spread / OI) | 49.28% / 24.0 |
| Risk Note |  | convexity_gate: spread 43.5% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: SHLD (2.89%), JEDI (1.24%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-02 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 13984 chars / No |
| Primary Risk | FCF down 30% YoY signals margin pressure; VA contract outcome is binary risk with draft RFP uncertainty. |
| Tribunal Summary | Strong book-to-bill (1.2x) and fortress balance sheet (AltmanZ 3.15) support the call thesis. However, the 30% FCF decline and pending VA contract RFP introduce margin and binary execution risks that temper the bullish conviction for a 30-60 DTE horizon. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CACI]], [[LHX]], [[PSN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -6.19 | 53.96% | 2.64 | 0.3687 | 4.88% | 0.2951 | 0.0 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** LDOS put/call volume ratio fell to the 5th percentile of its 1-year range (0.08): call activity is unusually dominant relative to this stock's own history.
- **[medium] `sentiment_price_divergence`:** LDOS sentiment reads bullish (0.90) while the share price fell 0.8% on Dec 1
- **[medium] `sentiment_price_divergence`:** LDOS sentiment reads bullish (0.88) while the share price fell 0.8% on Dec 1

### Active Narratives
- BofA Downgrades Leidos Holdings Amidst Healthcare Challenges *(sent=-0.7142857142857143)*
- Chip Stocks Rally Premarket, Cathie Wood Trims AMD Holding *(sent=0.5714285714285714)*
<!-- STAGE5_END -->
