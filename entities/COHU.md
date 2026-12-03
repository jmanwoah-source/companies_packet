---
ticker: COHU
name: "Cohu, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -21.64
quant_composite_score: 39.18
market_cap: 1854639609.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 6.15
s5_sv_pct: 48.2
s5_dtc: 5.71
s5_pc_vol: 5.396
s5_em_5d_pct: 12.3
s5_div: 0.496
s5_wc_mat: null
s5_updated: "2026-12-03"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/neutral
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
- signal/sympathy_lag
wiki_state_hash: a9beabc5c0454d224be0328457c316e90951c30c7f4b29926cde79fab7f6b5e7
---

# Cohu, Inc. (COHU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -21.64 / 39.18 |
| Market Cap | $1.85B (Sweet Spot $2B-$80B: No) |
| Price | 39.17 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.398 / 0.585 |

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

- Earnings: None scheduled in window
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AEHR]], [[FORM]], [[KLIC]], [[TER]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.15 | 48.2% | 5.71 | 5.3962 | 12.3% | 0.4958 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[KLIC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $72.63 sat 62% above COHU's price of $44.80 when this signal was computed (8 analysts)
- **[medium] `price_sentiment_divergence`:** COHU price up 5.4% with lower than average volume (662.52K vs 1.06M average, 0.6x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** COHU price up 3.6% with significantly lower volume (320.50K vs 1.14M average, 0.3x), weak move that may not be sustainable
<!-- STAGE5_END -->
