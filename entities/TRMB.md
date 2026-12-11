---
ticker: TRMB
name: "Trimble Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -52.65
quant_composite_score: 23.67
market_cap: 12470819254.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -22.06
s5_sv_pct: 56.11
s5_dtc: 3.3
s5_pc_vol: 0.774
s5_em_5d_pct: 4.68
s5_div: -0.288
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/ai_infra
- etf/grid
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 2f1c148d1e9e82c09f9878ee404630951a20b299127776d9a60a699de426642b
---

# Trimble Inc. (TRMB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -52.65 / 23.67 |
| Market Cap | $12.47B (Sweet Spot $2B-$80B: Yes) |
| Price | 54.40 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.255 / 0.752 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 148.39% / 359.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 60, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.26%), GRID (0.05%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADSK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -22.06 | 56.11% | 3.3 | 0.7742 | 4.68% | -0.2879 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ADSK]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $74.18 was 39% above TRMB's recorded price of $53.20 (11 analysts)
- **[medium] `price_sentiment_divergence`:** TRMB price down 2.3% with significantly lower volume (0 vs 2.61M average, 0.0x), weak move that may not be sustainable
- **[high] `short_volume_ratio_spike`:** Short selling pressure on TRMB surged to 103% of volume, well above its 20-day avg of 13%
<!-- STAGE5_END -->
