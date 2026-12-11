---
ticker: SNPS
name: "Synopsys, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -60.29
quant_composite_score: 19.85
market_cap: 77890714767.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.66
s5_sv_pct: 38.56
s5_dtc: 3.43
s5_pc_vol: 0.451
s5_em_5d_pct: 6.74
s5_div: -0.268
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 490cc63eff1426f1ad010730546ba77a97ba740d721ae4076b8dead30ff02f80
---

# Synopsys, Inc. (SNPS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -60.29 / 19.85 |
| Market Cap | $77.89B (Sweet Spot $2B-$80B: Yes) |
| Price | 406.45 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.361 / 0.954 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4586 / 0.6426 / 0.714 |
| Primary 0.45d Spread / OI / DTE | 22.81% / 402 / 35 |
| 25d Skew Norm / 5d Delta | 0.0150 / -0.1032 |
| 25d Call Wing (Spread / OI) | 37.62% / 141.0 |
| 25d Put Wing (Spread / OI) | 34.15% / 568.0 |
| Risk Note |  | convexity_gate: spread 22.8% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-08 (days: -3, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: SMH (2.26%), QTUM (1.21%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CDNS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.66 | 38.56% | 3.43 | 0.4505 | 6.74% | -0.2679 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[CDNS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $593.67 was 34% above SNPS's recorded price of $442.37 (25 analysts)
- **[medium] `sentiment_price_divergence`:** SNPS sentiment reads bullish (0.67) while the share price fell 3.3% on Dec 10
- **[medium] `price_sentiment_divergence`:** SNPS price down 3.3% with significantly lower volume (0 vs 2.08M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
