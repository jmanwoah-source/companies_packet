---
ticker: ALM
name: "Almonty Industries Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 36.85
quant_composite_score: 68.43
market_cap: 2045779820.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 9.54
s5_sv_pct: 44.0
s5_dtc: 4.16
s5_pc_vol: 0.589
s5_em_5d_pct: 18.97
s5_div: 0.306
s5_wc_mat: null
s5_updated: "2026-12-14"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
wiki_state_hash: 56d3dc149413ef20d8b3fe3af90c62ab3d9b5dbe29e8be4c91f46b61cbfeb359
---

# Almonty Industries Inc. (ALM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 36.85 / 68.43 |
| Market Cap | $2.05B (Sweet Spot $2B-$80B: Yes) |
| Price | 7.21 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.620 / 0.291 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 32 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: REMX (3.35%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.54 | 44.0% | 4.16 | 0.5893 | 18.97% | 0.306 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $20.35 was 182% above ALM's recorded price of $7.21 (13 analysts)
- **[high] `volume_spike_anomaly`:** ALM shows unusual volume spike: 33.31M vs 7.58M average (4.4x normal), indicating increased interest or potential news catalyst
- **[medium] `sentiment_price_divergence`:** ALM sentiment reads bullish (1.00) while the share price fell 6.1% on Dec 10
<!-- STAGE5_END -->
