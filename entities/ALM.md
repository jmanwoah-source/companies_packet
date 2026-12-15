---
ticker: ALM
name: "Almonty Industries Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 44.72
quant_composite_score: 72.36
market_cap: 2045779820.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 9.54
s5_sv_pct: 46.37
s5_dtc: 4.16
s5_pc_vol: 0.685
s5_em_5d_pct: 13.88
s5_div: 0.327
s5_wc_mat: null
s5_updated: "2026-12-15"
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
wiki_state_hash: 5f3f9bf51a07a41d9d637d4763a83e113cf438ce0f2e3a47429ad5c01c792c80
---

# Almonty Industries Inc. (ALM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 44.72 / 72.36 |
| Market Cap | $2.05B (Sweet Spot $2B-$80B: Yes) |
| Price | 7.21 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.744 / 0.335 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8928 / 1.0672 / 0.837 |
| Primary 0.45d Spread / OI / DTE | 26.67% / 133 / 31 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 160.00% / 560.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: spread 26.7% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: REMX (3.35%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.54 | 46.37% | 4.16 | 0.6846 | 13.88% | 0.3267 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $20.33 was 172% above ALM's recorded price of $7.47 (13 analysts)
- **[medium] `price_sentiment_divergence`:** ALM price up 3.6% with lower than average volume (5.36M vs 7.28M average, 0.7x), weak move that may not be sustainable
- **[high] `volume_spike_anomaly`:** ALM shows unusual volume spike: 33.31M vs 7.58M average (4.4x normal), indicating increased interest or potential news catalyst
<!-- STAGE5_END -->
