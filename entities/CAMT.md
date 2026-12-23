---
ticker: CAMT
name: "Camtek Ltd."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -78.36
quant_composite_score: 10.82
market_cap: 4322548252.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 8.51
s5_sv_pct: 59.87
s5_dtc: 7.69
s5_pc_vol: 0.107
s5_em_5d_pct: 10.24
s5_div: 0.058
s5_wc_mat: null
s5_updated: "2026-12-23"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
wiki_state_hash: 37698a7311ce1d58e9e8715dcd87298790c9e06bbd2a2f2a849479711a1fcb58
---

# Camtek Ltd. (CAMT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -78.36 / 10.82 |
| Market Cap | $4.32B (Sweet Spot $2B-$80B: Yes) |
| Price | 92.51 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.090 / 0.987 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7017 / 0.7705 / 0.911 |
| Primary 0.45d Spread / OI / DTE | 58.06% / 9 / 58 |
| 25d Skew Norm / 5d Delta | 0.2273 / N/A |
| 25d Call Wing (Spread / OI) | 73.68% / 10013.0 |
| 25d Put Wing (Spread / OI) | 54.95% / 9.0 |
| Risk Note |  | convexity_gate: spread 58.1%; OI 9 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-17 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ONTO]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.51 | 59.87% | 7.69 | 0.1072 | 10.24% | 0.0583 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $139.36 was 73% above CAMT's recorded price of $80.42 (11 analysts)
- **[medium] `price_sentiment_divergence`:** CAMT price down 10.2% with significantly lower volume (0 vs 689.13K average, 0.0x), weak move that may not be sustainable
- **[medium] `analyst_called_it`:** CAMT fell 20.4% over the 5 sessions to Dec 10. Shane Brett at Morgan Stanley cut its price target to $152 on Sep 28, 66 days before the move began. Of the 5 firms that published a price target on CAMT in the 90 days before the move, 3 had revised downward, 2 had revised upward and 0 left targets unchanged.
<!-- STAGE5_END -->
