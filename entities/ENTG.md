---
ticker: ENTG
name: "Entegris, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -54.82
quant_composite_score: 22.59
market_cap: 24440360000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -1.06
s5_sv_pct: 64.81
s5_dtc: 2.32
s5_pc_vol: 0.44
s5_em_5d_pct: 9.76
s5_div: -0.004
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/semi_subsystems
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/retail_crowded
- signal/sympathy_lag
wiki_state_hash: 0acc1eeb5de7456ca4715ce84aa6211ac2d27aadb5f95fba889a0a274d1a6559
---

# Entegris, Inc. (ENTG)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -54.82 / 22.59 |
| Market Cap | $24.44B (Sweet Spot $2B-$80B: Yes) |
| Price | 159.95 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.320 / 0.843 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6950 / 1.0418 / 0.667 |
| Primary 0.45d Spread / OI / DTE | 19.00% / 22 / 58 |
| 25d Skew Norm / 5d Delta | 0.0717 / 0.0066 |
| 25d Call Wing (Spread / OI) | 62.63% / 27.0 |
| 25d Put Wing (Spread / OI) | 40.56% / 43.0 |
| Risk Note |  | convexity_gate: spread 19.0%; OI 22 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 48, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[MKSI]], [[Q]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -1.06 | 64.81% | 2.32 | 0.4402 | 9.76% | -0.0042 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MKSI]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $183.00 was 26% above ENTG's recorded price of $144.72 (15 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on ENTG surged to 31% of volume, well above its 20-day avg of 19%
- **[medium] `price_sentiment_divergence`:** ENTG price down 7.7% with significantly lower volume (0 vs 3.09M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
