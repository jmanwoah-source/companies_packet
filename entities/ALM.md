---
ticker: ALM
name: "Almonty Industries Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -20.0
quant_composite_score: 40.0
market_cap: 2652987700.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 53.05
s5_dtc: 4.51
s5_pc_vol: 0.225
s5_em_5d_pct: 11.13
s5_div: 0.157
s5_wc_mat: null
s5_updated: "2026-12-28"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: b303c6834af711f6f713bc881f78ffde39eb492702db788bef05548eebd884f9
---

# Almonty Industries Inc. (ALM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -20.00 / 40.00 |
| Market Cap | $2.65B (Sweet Spot $2B-$80B: Yes) |
| Price | 9.35 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.441 / 0.614 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.9036 / 0.8141 / 1.110 |
| Primary 0.45d Spread / OI / DTE | 19.05% / 1399 / 53 |
| 25d Skew Norm / 5d Delta | 0.0142 / 0.0350 |
| 25d Call Wing (Spread / OI) | 75.00% / 1304.0 |
| 25d Put Wing (Spread / OI) | 35.29% / 303.0 |
| Risk Note |  | convexity_gate: spread 19.0% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: REMX (4.98%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 53.05% | 4.51 | 0.2249 | 11.13% | 0.1569 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $20.50 was 119% above ALM's recorded price of $9.35 (13 analysts)
- **[medium] `short_interest_spike`:** Short interest in ALM rose 26% to 34.57M shares (15.2% of float, ~4.5 days to cover)
- **[medium] `price_sentiment_divergence`:** ALM price up 10.3% with significantly lower volume (0 vs 8.29M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
