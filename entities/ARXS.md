---
ticker: ARXS
name: "Arxis, Inc. Class A Common Stock"
pillar: DEFENSE
tier: NEUTRAL
net_score: -26.13
quant_composite_score: 36.94
market_cap: 23242441212.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 4.01
s5_sv_pct: 45.02
s5_dtc: 8.8
s5_pc_vol: 1.667
s5_em_5d_pct: 8.04
s5_div: 0.538
s5_wc_mat: 0.027
s5_updated: "2026-12-16"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 54d4e4cb35eea0fd77503a24f9adeaf6ecbc32c867f91422464672b92db5ce92
---

# Arxis, Inc. Class A Common Stock (ARXS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -26.13 / 36.94 |
| Market Cap | $23.24B (Sweet Spot $2B-$80B: Yes) |
| Price | 54.00 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.477 / 0.704 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4857 / 0.5806 / 0.837 |
| Primary 0.45d Spread / OI / DTE | 106.09% / 21 / 30 |
| 25d Skew Norm / 5d Delta | 0.2386 / N/A |
| 25d Call Wing (Spread / OI) | 174.47% / 15.0 |
| 25d Put Wing (Spread / OI) | 164.71% / 27.0 |
| Risk Note |  | convexity_gate: spread 106.1%; OI 21 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[HWM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 45.02% | 8.8 | 1.6667 | 8.04% | 0.5383 | 0.027 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** ARXS sentiment reads bullish (1.00) while the share price fell 1.5% on Dec 15
- **[medium] `insider_sell_signal`:** Insiders at Arxis, Inc. (ARXS) sold $989.0M worth of shares across 8 trades in the past 30 days
- **[medium] `analyst_target_divergence`:** Analyst mean target $66.44 was 27% above ARXS's recorded price of $52.20 (9 analysts)
<!-- STAGE5_END -->
