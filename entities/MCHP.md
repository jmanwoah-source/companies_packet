---
ticker: MCHP
name: "Microchip Technology Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: WATCHLIST
net_score: -71.38
quant_composite_score: 14.31
market_cap: 32854780362.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.99
s5_sv_pct: 57.15
s5_dtc: 1.83
s5_pc_vol: 0.116
s5_em_5d_pct: 9.01
s5_div: 0.17
s5_wc_mat: 0.284
s5_updated: "2026-11-29"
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
wiki_state_hash: 463331269eb6a4ea68fb6b0dd4df2e5b6a8808034a33c3650360e154094c285d
---

# Microchip Technology Incorporated (MCHP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -71.38 / 14.31 |
| Market Cap | $32.85B (Sweet Spot $2B-$80B: Yes) |
| Price | 60.37 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.198 / 0.959 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5334 / 0.8828 / 0.604 |
| Primary 0.45d Spread / OI / DTE | 25.00% / 518 / 48 |
| 25d Skew Norm / 5d Delta | 0.2600 / N/A |
| 25d Call Wing (Spread / OI) | 19.35% / 3676.0 |
| 25d Put Wing (Spread / OI) | 27.91% / 2696.0 |
| Risk Note |  | convexity_gate: spread 25.0% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.60%), DTCR (1.65%), ROBO (1.27%), QTUM (0.99%), SMH (0.83%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[NXPI]], [[ON]], [[SLAB]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.99 | 57.15% | 1.83 | 0.1162 | 9.01% | 0.1696 | 0.284 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ALGM]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $85.28 sits 41% above current price $60.37 for MCHP (25 analysts)
- **[medium] `options_oi_wall_concentration`:** MCHP has a large call open-interest wall at the $70 strike for 2026-12-18: 97,186 contracts, 35% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `price_sentiment_divergence`:** MCHP price up 4.7% with lower than average volume (11.25M vs 16.56M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
