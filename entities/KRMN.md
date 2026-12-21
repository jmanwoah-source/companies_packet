---
ticker: KRMN
name: "Karman Holdings Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -16.11
quant_composite_score: 41.95
market_cap: 5094595428.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 18.64
s5_sv_pct: 59.07
s5_dtc: 6.11
s5_pc_vol: 0.078
s5_em_5d_pct: 11.07
s5_div: -0.149
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/defense
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 5c7fe9912a5b16910eb0c73478ff73575ad0877085ce75467878403990a4146c
---

# Karman Holdings Inc. (KRMN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -16.11 / 41.95 |
| Market Cap | $5.09B (Sweet Spot $2B-$80B: Yes) |
| Price | 38.44 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.556 / 0.694 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6876 / 0.8664 / 0.794 |
| Primary 0.45d Spread / OI / DTE | 38.81% / 0 / 60 |
| 25d Skew Norm / 5d Delta | 0.0445 / -0.0466 |
| 25d Call Wing (Spread / OI) | 37.04% / 0.0 |
| 25d Put Wing (Spread / OI) | 24.39% / 0.0 |
| Risk Note |  | convexity_gate: spread 38.8%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: SHLD (0.74%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[KTOS]], [[MRCY]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 18.64 | 59.07% | 6.11 | 0.0782 | 11.07% | -0.1492 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $66.00 was 84% above KRMN's recorded price of $35.87 (13 analysts)
- **[medium] `sentiment_price_divergence`:** KRMN sentiment reads bullish (0.33) while the share price fell 2.7% on Dec 16
- **[medium] `price_sentiment_divergence`:** KRMN price up 4.5% with lower than average volume (2.28M vs 2.89M average, 0.8x), weak move that may not be sustainable
<!-- STAGE5_END -->
