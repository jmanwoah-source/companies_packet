---
ticker: MCHP
name: "Microchip Technology Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: WATCHLIST
net_score: -65.0
quant_composite_score: 17.5
market_cap: 34013976688.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -3.35
s5_sv_pct: 34.67
s5_dtc: 1.83
s5_pc_vol: 0.114
s5_em_5d_pct: 7.7
s5_div: -0.384
s5_wc_mat: 0.284
s5_updated: "2026-12-04"
tags:
- pillar/semi_subsystems
- etf/dtcr
- etf/qtum
- etf/robo
- etf/smh
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: b7c8b6f1b79c0aa313effd810c599eb72e10538abcff0cef4181880889d7093d
---

# Microchip Technology Incorporated (MCHP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -65.00 / 17.50 |
| Market Cap | $34.01B (Sweet Spot $2B-$80B: Yes) |
| Price | 62.50 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.283 / 0.942 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5623 / 0.9890 / 0.569 |
| Primary 0.45d Spread / OI / DTE | 54.05% / 0 / 49 |
| 25d Skew Norm / 5d Delta | 0.0395 / -0.2205 |
| 25d Call Wing (Spread / OI) | 90.91% / 0.0 |
| 25d Put Wing (Spread / OI) | 84.44% / 0.0 |
| Risk Note |  | convexity_gate: spread 54.1%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.59%), DTCR (1.82%), ROBO (1.35%), QTUM (1.00%), SMH (0.87%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[NXPI]], [[ON]], [[SLAB]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -3.35 | 34.67% | 1.83 | 0.1135 | 7.7% | -0.3837 | 0.284 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LSCC]], [[TXN]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $85.08 was 27% above MCHP's $66.84 price on Dec 4 (25 analysts)
- **[medium] `options_oi_wall_concentration`:** MCHP has a large call open-interest wall at the $65 strike for 2026-12-18: 51,320 contracts, 27% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `price_sentiment_divergence`:** MCHP price down 4.0% with lower than average volume (12.26M vs 15.89M average, 0.8x), weak move that may not be sustainable
<!-- STAGE5_END -->
