---
ticker: HIMX
name: "Himax Technologies, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 52.26
quant_composite_score: 76.13
market_cap: 1294240282.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 42.85
s5_dtc: 2.56
s5_pc_vol: 0.442
s5_em_5d_pct: 17.39
s5_div: 0.622
s5_wc_mat: null
s5_updated: "2026-12-14"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/neutral
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
wiki_state_hash: 89ef9f8850a3482e0a849285a4dd613cd1e3cafb06ba0e5737a896dfad0323ac
---

# Himax Technologies, Inc. (HIMX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 52.26 / 76.13 |
| Market Cap | $1.29B (Sweet Spot $2B-$80B: No) |
| Price | 7.42 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.585 / 0.092 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 32 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 155.56% / 126.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 42.85% | 2.56 | 0.4416 | 17.39% | 0.6222 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $19.60 was 164% above HIMX's recorded price of $7.42 (2 analysts)
- **[medium] `options_oi_wall_concentration`:** HIMX has a large call open-interest wall at the $10 strike for 2027-01-15: 13,568 contracts, 15% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `price_sentiment_divergence`:** HIMX price down 5.0% with significantly lower volume (0 vs 1.27M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
