---
ticker: ALM
name: "Almonty Industries Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -22.76
quant_composite_score: 38.62
market_cap: 2082666280.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 4.01
s5_sv_pct: 47.86
s5_dtc: 4.62
s5_pc_vol: 0.115
s5_em_5d_pct: 12.16
s5_div: 0.583
s5_wc_mat: null
s5_updated: "2026-12-02"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 9d69bb3b270144e8c63fc251719929401234a375068be0d84a0b2f16bd49b523
---

# Almonty Industries Inc. (ALM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -22.76 / 38.62 |
| Market Cap | $2.08B (Sweet Spot $2B-$80B: Yes) |
| Price | 7.34 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.394 / 0.591 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-12 (days: -20, tag: CLEAN_WINDOW)
- Constituent ETFs: REMX (3.19%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 47.86% | 4.62 | 0.1145 | 12.16% | 0.5833 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $20.58 sits 151% above current price $8.18 for ALM (13 analysts)
- **[medium] `sentiment_anomaly`:** ALM showing significant sentiment anomaly: -1.00 (2.2σ below its recent baseline)
- **[medium] `price_sentiment_divergence`:** ALM price up 8.3% with significantly lower volume (2.52M vs 6.36M average, 0.4x), weak move that may not be sustainable
<!-- STAGE5_END -->
