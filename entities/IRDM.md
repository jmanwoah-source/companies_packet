---
ticker: IRDM
name: "Iridium Communications Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 48.49
quant_composite_score: 74.25
market_cap: 4841237295.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -22.23
s5_sv_pct: 59.62
s5_dtc: 3.63
s5_pc_vol: 0.051
s5_em_5d_pct: 5.36
s5_div: -0.017
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/defense
- etf/jedi
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/sympathy_lag
wiki_state_hash: 70bd972225930eabd3a8c2b8e163b5eedff22c8e9cd09052365dd5c7fc7ddf29
---

# Iridium Communications Inc. (IRDM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 48.49 / 74.25 |
| Market Cap | $4.84B (Sweet Spot $2B-$80B: Yes) |
| Price | 45.68 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.725 / 0.275 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 31 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 194.67% / 980.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (2.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ASTS]], [[VSAT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -22.23 | 59.62% | 3.63 | 0.0513 | 5.36% | -0.0167 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[VSAT]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** IRDM sentiment reads bullish (0.57) while the share price fell 0.5% on Dec 11
- **[medium] `sentiment_price_divergence`:** IRDM sentiment reads bullish (0.50) while the share price fell 0.8% on Dec 10
- **[high] `short_volume_ratio_spike`:** Short selling pressure on IRDM surged to 228% of volume, well above its 20-day avg of 19%
<!-- STAGE5_END -->
