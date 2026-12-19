---
ticker: ALB
name: "Albemarle Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -57.56
quant_composite_score: 21.22
market_cap: 9591840527.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 33.58
s5_sv_pct: 64.32
s5_dtc: 5.43
s5_pc_vol: 0.382
s5_em_5d_pct: 6.53
s5_div: 0.136
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 7dd2a0a7a9ac34e4ee702cb97ebf640e813370c5207072cb6fb30721d0932650
---

# Albemarle Corporation (ALB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -57.56 / 21.22 |
| Market Cap | $9.59B (Sweet Spot $2B-$80B: Yes) |
| Price | 81.28 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.247 / 0.804 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4906 / 0.4466 / 1.099 |
| Primary 0.45d Spread / OI / DTE | 40.94% / 5 / 42 |
| 25d Skew Norm / 5d Delta | 0.0243 / N/A |
| 25d Call Wing (Spread / OI) | 76.92% / 37.0 |
| 25d Put Wing (Spread / OI) | 58.30% / 0.0 |
| Risk Note |  | convexity_gate: spread 40.9%; OI 5 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 53, tag: CLEAN_WINDOW)
- Constituent ETFs: REMX (8.47%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 33.58 | 64.32% | 5.43 | 0.3824 | 6.53% | 0.1356 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $127.98 was 55% above ALB's recorded price of $82.16 (21 analysts)
- **[medium] `sentiment_price_divergence`:** ALB sentiment reads bearish (-0.14) while the share price rose 5.0% on Dec 17
- **[medium] `price_sentiment_divergence`:** ALB price up 5.0% with significantly lower volume (0 vs 2.02M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
