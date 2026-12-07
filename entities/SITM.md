---
ticker: SITM
name: "SiTime Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -49.29
quant_composite_score: 25.36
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
s5_d30: -4.01
s5_sv_pct: 33.69
s5_dtc: 1.38
s5_pc_vol: 1.718
s5_em_5d_pct: 11.55
s5_div: 0.587
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 0f6c763e6ba737b625bc6d476f46d11ec1dd88bcfb611c3a3ed9eede5577677a
---

# SiTime Corporation (SITM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -49.29 / 25.36 |
| Market Cap | $12.82B (Sweet Spot $2B-$80B: Yes) |
| Price | 424.31 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.396 / 0.855 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9157 / 4.3652 / 0.210 |
| Primary 0.45d Spread / OI / DTE | 113.61% / 0 / 39 |
| 25d Skew Norm / 5d Delta | -0.2174 / -0.3858 |
| 25d Call Wing (Spread / OI) | 154.78% / 0.0 |
| 25d Put Wing (Spread / OI) | 147.41% / 0.0 |
| Risk Note |  | convexity_gate: spread 113.6%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.27%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MCHP]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 33.69% | 1.38 | 1.7184 | 11.55% | 0.5866 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $233.06 was 64% above SITM's recorded price of $141.44 (12 analysts)
- **[medium] `sentiment_price_divergence`:** SITM sentiment reads bearish (-0.67) while the share price rose 4.4% on Dec 3
- **[medium] `options_skew_extreme`:** SITM 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
