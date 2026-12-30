---
ticker: PI
name: "Impinj, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -54.14
quant_composite_score: 22.93
market_cap: 6247213578.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 21.11
s5_sv_pct: 67.08
s5_dtc: 5.55
s5_pc_vol: 18.786
s5_em_5d_pct: 8.25
s5_div: 0.583
s5_wc_mat: 0.027
s5_updated: "2026-12-30"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 06d11280ca8492d650dfd63ad7711a026292dd73628923cd2f7e6640e4a76438
---

# Impinj, Inc. (PI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -54.14 / 22.93 |
| Market Cap | $6.25B (Sweet Spot $2B-$80B: Yes) |
| Price | 202.44 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.158 / 0.674 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.7424 / 0.5828 / 1.274 |
| Primary 0.45d Spread / OI / DTE | 21.96% / 14 / 51 |
| 25d Skew Norm / 5d Delta | 0.0757 / 0.0363 |
| 25d Call Wing (Spread / OI) | 57.36% / 71.0 |
| 25d Put Wing (Spread / OI) | 43.14% / 1.0 |
| Risk Note |  | convexity_gate: spread 22.0%; OI 14 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 36, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.74%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 21.11 | 67.08% | 5.55 | 18.7857 | 8.25% | 0.5833 | 0.027 |

### PRO Anomalies
- **[high] `options_pc_ratio_extreme`:** PI put/call volume ratio reached the 100th percentile of its 1-year range (18.79): put activity is unusually heavy relative to this stock's own history.
- **[medium] `sentiment_price_divergence`:** PI sentiment reads bullish (1.00) while the share price fell 2.1% on Dec 24
- **[medium] `options_pc_ratio_extreme`:** PI put/call volume ratio reached the 99th percentile of its 1-year range (12.24): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
