---
ticker: UEC
name: "Uranium Energy Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -54.0
quant_composite_score: 23.0
market_cap: 2557218600.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "OK"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 22.65
s5_sv_pct: 44.88
s5_dtc: 6.78
s5_pc_vol: 0.302
s5_em_5d_pct: 10.79
s5_div: -0.004
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/energy_materials
- etf/ura
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 712f7578922d2c8e2128c41c6c695ebc58ab08bbe1a923f36485d13a5495b8d9
---

# Uranium Energy Corp. (UEC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -54.00 / 23.00 |
| Market Cap | $2.56B (Sweet Spot $2B-$80B: Yes) |
| Price | 5.16 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / OK |
| Bull / Bear Edge | 0.248 / 0.761 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 31 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 16.22% / 1878.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-10 (days: -5, tag: CLEAN_WINDOW)
- Constituent ETFs: URA (3.45%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 22.65 | 44.88% | 6.78 | 0.3016 | 10.79% | -0.0041 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $13.60 was 153% above UEC's recorded price of $5.37 (11 analysts)
- **[medium] `price_sentiment_divergence`:** UEC price up 4.1% with significantly lower volume (0 vs 13.07M average, 0.0x), weak move that may not be sustainable
- **[medium] `insider_cluster_buy`:** UEC: 3 insiders, including 3 officers, reported $252,255 in purchases from 2026-12-11 to 2026-12-11.
<!-- STAGE5_END -->
