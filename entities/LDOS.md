---
ticker: LDOS
name: "Leidos Holdings, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 59.34
quant_composite_score: 79.67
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
s5_d30: -4.97
s5_sv_pct: 53.12
s5_dtc: 2.64
s5_pc_vol: 0.224
s5_em_5d_pct: 5.09
s5_div: 0.334
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: d7b24863203133fe0acfefacdae68714b8b5a11b99e4ea076ab963d67157b183
---

# Leidos Holdings, Inc. (LDOS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 59.34 / 79.67 |
| Market Cap | $17.16B (Sweet Spot $2B-$80B: Yes) |
| Price | 140.67 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.766 / 0.186 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3749 / 0.3599 / 1.042 |
| Primary 0.45d Spread / OI / DTE | 27.59% / 31 / 38 |
| 25d Skew Norm / 5d Delta | 0.0976 / 0.1514 |
| 25d Call Wing (Spread / OI) | 28.57% / 42.0 |
| 25d Put Wing (Spread / OI) | 116.67% / 24.0 |
| Risk Note |  | convexity_gate: spread 27.6%; OI 31 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CACI]], [[LHX]], [[PSN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.97 | 53.12% | 2.64 | 0.2241 | 5.09% | 0.334 | 0.0 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on LDOS surged to 197% of volume, well above its 20-day avg of 15%
- **[medium] `price_sentiment_divergence`:** LDOS price down 2.0% with significantly lower volume (0 vs 1.04M average, 0.0x), weak move that may not be sustainable
- **[medium] `options_pc_ratio_extreme`:** LDOS put/call volume ratio fell to the 5th percentile of its 1-year range (0.08): call activity is unusually dominant relative to this stock's own history.

### Active Narratives
- BofA Downgrades Leidos Holdings Amidst Healthcare Challenges *(sent=-0.7142857142857143)*
- Chip Stocks Rally Premarket, Cathie Wood Trims AMD Holding *(sent=0.5714285714285714)*
<!-- STAGE5_END -->
