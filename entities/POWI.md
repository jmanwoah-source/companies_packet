---
ticker: POWI
name: "Power Integrations, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 38.86
quant_composite_score: 69.43
market_cap: 2255956340.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 67.85
s5_dtc: 6.98
s5_pc_vol: 0.057
s5_em_5d_pct: 8.11
s5_div: 0.02
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 949930d447daaec3c61d969e7037dfde24dc6eddfc40a270c1179a3a6edf055a
---

# Power Integrations, Inc. (POWI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 38.86 / 69.43 |
| Market Cap | $2.26B (Sweet Spot $2B-$80B: Yes) |
| Price | 40.37 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.533 / 0.184 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 32 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 52, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.49%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DIOD]], [[MPWR]], [[NVTS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 67.85% | 6.98 | 0.0571 | 8.11% | 0.0197 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[NVTS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $58.50 was 44% above POWI's recorded price of $40.37 (4 analysts)
- **[medium] `sentiment_price_divergence`:** POWI sentiment reads bullish (0.67) while the share price fell 5.8% on Dec 10
- **[medium] `price_sentiment_divergence`:** POWI price down 5.8% with significantly lower volume (0 vs 706.66K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
