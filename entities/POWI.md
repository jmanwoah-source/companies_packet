---
ticker: POWI
name: "Power Integrations, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 46.45
quant_composite_score: 73.22
market_cap: 2255956340.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 52.07
s5_dtc: 6.98
s5_pc_vol: 0.167
s5_em_5d_pct: 8.45
s5_div: 0.02
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: fb34a3a14e6fbea41b75de04b7257cca7448ad53a536f066607c831d634228d3
---

# Power Integrations, Inc. (POWI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 46.45 / 73.22 |
| Market Cap | $2.26B (Sweet Spot $2B-$80B: Yes) |
| Price | 40.37 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.640 / 0.212 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6637 / 0.8314 / 0.798 |
| Primary 0.45d Spread / OI / DTE | 108.66% / 19 / 31 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: spread 108.7%; OI 19 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 51, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.49%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DIOD]], [[MPWR]], [[NVTS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 52.07% | 6.98 | 0.1667 | 8.45% | 0.0197 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[DIOD]], [[MPWR]], [[NVTS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $58.50 was 45% above POWI's recorded price of $40.33 (4 analysts)
- **[medium] `sentiment_price_divergence`:** POWI sentiment reads bullish (0.67) while the share price fell 5.8% on Dec 10
- **[medium] `price_sentiment_divergence`:** POWI price down 5.8% with significantly lower volume (0 vs 706.66K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
