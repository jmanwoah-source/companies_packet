---
ticker: ALM
name: "Almonty Industries Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -12.78
quant_composite_score: 43.61
market_cap: 2652987700.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.63
s5_sv_pct: 60.66
s5_dtc: 4.51
s5_pc_vol: 0.218
s5_em_5d_pct: 13.13
s5_div: 0.3
s5_wc_mat: null
s5_updated: "2026-12-30"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
wiki_state_hash: d950121590e06197e621226e7bde8339ccbcfe566c37057d569f9dcf2b91c9e5
---

# Almonty Industries Inc. (ALM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -12.78 / 43.61 |
| Market Cap | $2.65B (Sweet Spot $2B-$80B: Yes) |
| Price | 9.35 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.339 / 0.448 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.9775 / 0.7810 / 1.252 |
| Primary 0.45d Spread / OI / DTE | 33.33% / 1558 / 51 |
| 25d Skew Norm / 5d Delta | -0.0242 / -0.0656 |
| 25d Call Wing (Spread / OI) | 88.89% / 1370.0 |
| 25d Put Wing (Spread / OI) | 40.00% / 398.0 |
| Risk Note |  | convexity_gate: spread 33.3% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: REMX (4.98%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.63 | 60.66% | 4.51 | 0.2185 | 13.13% | 0.3001 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $20.37 was 112% above ALM's recorded price of $9.58 (13 analysts)
- **[medium] `short_interest_spike`:** Short interest in ALM rose 26% to 34.57M shares (15.2% of float, ~4.5 days to cover)
- **[medium] `price_sentiment_divergence`:** ALM price up 2.4% with significantly lower volume (0 vs 8.97M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
