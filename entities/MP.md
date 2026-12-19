---
ticker: MP
name: "MP Materials Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -65.92
quant_composite_score: 17.04
market_cap: 6258988637.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.54
s5_sv_pct: 43.53
s5_dtc: 5.5
s5_pc_vol: 0.23
s5_em_5d_pct: 9.62
s5_div: 0.125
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
- signal/retail_crowded
wiki_state_hash: d71cc9bafd708aaacc252f44f0c9c9c49d1aa4e2872e0cb7d72c823755607d41
---

# MP Materials Corp. (MP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -65.92 / 17.04 |
| Market Cap | $6.26B (Sweet Spot $2B-$80B: Yes) |
| Price | 35.11 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.208 / 0.880 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6559 / 0.6645 / 0.987 |
| Primary 0.45d Spread / OI / DTE | 25.47% / 48 / 42 |
| 25d Skew Norm / 5d Delta | 0.1772 / 0.2560 |
| 25d Call Wing (Spread / OI) | 75.11% / 29.0 |
| 25d Put Wing (Spread / OI) | 117.20% / 3.0 |
| Risk Note |  | convexity_gate: spread 25.5%; OI 48 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: REMX (6.48%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 6151 chars / No |
| Primary Risk | Fortress balance sheet ($1.8B cash), major strategic floor (DoW/Apple), and high AltmanZ (3.13) strongly contradict bearish thesis. |
| Tribunal Summary | MP Materials is a strategic national asset with fortress liquidity ($1.8B) and secured demand (DoW/Apple). The PUT thesis is severely undermined by the lack of financial distress and presence of government-backed revenue floors, creating a high risk of a squeeze or fundamental rebound. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.54 | 43.53% | 5.5 | 0.2302 | 9.62% | 0.1251 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $62.94 was 89% above MP's recorded price of $33.20 (16 analysts)
- **[medium] `price_sentiment_divergence`:** MP price up 2.1% with significantly lower volume (0 vs 6.80M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** MP price down 2.4% with significantly lower volume (0 vs 6.62M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
