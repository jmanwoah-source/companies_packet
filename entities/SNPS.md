---
ticker: SNPS
name: "Synopsys, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -39.88
quant_composite_score: 30.06
market_cap: 77890714767.0
execution_sweet_spot: true
options_gate: "NOTE_EARNINGS"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -14.63
s5_sv_pct: 23.52
s5_dtc: 3.8
s5_pc_vol: 0.621
s5_em_5d_pct: 8.66
s5_div: -0.117
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_earnings
- signal/skew_extreme
wiki_state_hash: 820bbd35a9b5d6398a33e2b61345252bab6abf04c557b2df1cfaf6b80c70b644
---

# Synopsys, Inc. (SNPS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -39.88 / 30.06 |
| Market Cap | $77.89B (Sweet Spot $2B-$80B: Yes) |
| Price | 406.45 |
| Options Gate / Structure | NOTE_EARNINGS / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.339 / 0.698 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5543 / 0.5390 / 1.028 |
| Primary 0.45d Spread / OI / DTE | 26.42% / 0 / 46 |
| 25d Skew Norm / 5d Delta | 0.1182 / 0.0558 |
| 25d Call Wing (Spread / OI) | 72.92% / 0.0 |
| 25d Put Wing (Spread / OI) | 46.15% / 0.0 |
| Risk Note |  | convexity_gate: spread 26.4%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-08 (days: 1, tag: EARNINGS_BINARY_AVOID)
- Constituent ETFs: SMH (2.26%), QTUM (1.21%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CDNS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.63 | 23.52% | 3.8 | 0.6207 | 8.66% | -0.1175 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $596.20 was 46% above SNPS's recorded price of $406.45 (25 analysts)
- **[medium] `options_skew_extreme`:** SNPS 25-delta skew steepened to the 95th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `sentiment_price_divergence`:** SNPS sentiment reads bullish (0.33) while the share price fell 2.0% on Dec 2
<!-- STAGE5_END -->
