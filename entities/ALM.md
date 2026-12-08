---
ticker: ALM
name: "Almonty Industries Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 41.8
quant_composite_score: 70.9
market_cap: 2085503700.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 11.7
s5_sv_pct: 58.1
s5_dtc: 4.62
s5_pc_vol: 0.195
s5_em_5d_pct: 14.02
s5_div: 0.17
s5_wc_mat: null
s5_updated: "2026-12-08"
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
wiki_state_hash: bdcb697e5259a9aa754ac16130d87d64918352395205be493e37e827ee7c4a4c
---

# Almonty Industries Inc. (ALM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 41.80 / 70.90 |
| Market Cap | $2.09B (Sweet Spot $2B-$80B: Yes) |
| Price | 7.35 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.698 / 0.320 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7416 / 1.1361 / 0.653 |
| Primary 0.45d Spread / OI / DTE | 166.67% / 126 / 38 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 120.00% / 114.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: spread 166.7% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: REMX (3.42%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 11.7 | 58.1% | 4.62 | 0.1951 | 14.02% | 0.1695 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $20.57 was 189% above ALM's recorded price of $7.10 (13 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ALM surged to 325% of volume, well above its 20-day avg of 17%
- **[medium] `price_sentiment_divergence`:** ALM price down 3.5% with significantly lower volume (0 vs 6.52M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
