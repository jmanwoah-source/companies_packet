---
ticker: SITM
name: "SiTime Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -80.17
quant_composite_score: 9.91
market_cap: 12818277807.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 32.78
s5_dtc: 1.38
s5_pc_vol: 1.272
s5_em_5d_pct: 13.06
s5_div: 0.636
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 4657268e3ad3809d215dc7295a2797f2bca6e61c6910e8dede0b2de5a9a85d0c
---

# SiTime Corporation (SITM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -80.17 / 9.91 |
| Market Cap | $12.82B (Sweet Spot $2B-$80B: Yes) |
| Price | 424.31 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.136 / 1.073 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9013 / 4.3652 / 0.206 |
| Primary 0.45d Spread / OI / DTE | 88.37% / 7 / 38 |
| 25d Skew Norm / 5d Delta | 0.0913 / N/A |
| 25d Call Wing (Spread / OI) | 146.32% / 10.0 |
| 25d Put Wing (Spread / OI) | 105.26% / 29.0 |
| Risk Note |  | convexity_gate: spread 88.4%; OI 7 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.27%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MCHP]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 32.78% | 1.38 | 1.2716 | 13.06% | 0.6358 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** SITM sentiment reads bearish (-0.83) while the share price rose 1.5% on Dec 7
- **[high] `analyst_called_it`:** SITM fell 70.5% over the 5 sessions to Dec 7. Joseph Moore at Morgan Stanley cut its price target to $370 on Sep 17, 74 days before the move began. Of the 3 firms that published a price target on SITM in the 90 days before the move, 1 had revised downward, 0 had revised upward and 2 left targets unchanged.
- **[medium] `analyst_target_divergence`:** Analyst mean target $232.97 was 79% above SITM's recorded price of $130.09 (12 analysts)
<!-- STAGE5_END -->
