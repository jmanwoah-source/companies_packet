---
ticker: MCHP
name: "Microchip Technology Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: WATCHLIST
net_score: -64.04
quant_composite_score: 17.98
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
s5_d30: 4.24
s5_sv_pct: 56.42
s5_dtc: 1.83
s5_pc_vol: 1.189
s5_em_5d_pct: 7.56
s5_div: -0.374
s5_wc_mat: 0.284
s5_updated: "2026-12-03"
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
wiki_state_hash: 208e1306a77ba4f7d7cf2de43ac72a4b6edb4458faf21bc942b4498fd661db78
---

# Microchip Technology Incorporated (MCHP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -64.04 / 17.98 |
| Market Cap | $32.85B (Sweet Spot $2B-$80B: Yes) |
| Price | 60.37 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.266 / 0.911 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4658 / 0.9382 / 0.496 |
| Primary 0.45d Spread / OI / DTE | 57.89% / 0 / 50 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 87.72% / 0.0 |
| Risk Note |  | convexity_gate: spread 57.9%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.60%), DTCR (1.65%), ROBO (1.27%), QTUM (0.99%), SMH (0.83%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[NXPI]], [[ON]], [[SLAB]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.24 | 56.42% | 1.83 | 1.189 | 7.56% | -0.3736 | 0.284 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ADI]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $85.08 sat 37% above MCHP's price of $61.83 when this signal was computed (25 analysts)
- **[medium] `options_oi_wall_concentration`:** MCHP has a large call open-interest wall at the $65 strike for 2026-12-18: 51,300 contracts, 28% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `price_sentiment_divergence`:** MCHP price down 4.0% with lower than average volume (12.26M vs 15.89M average, 0.8x), weak move that may not be sustainable
<!-- STAGE5_END -->
