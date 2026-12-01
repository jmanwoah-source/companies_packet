---
ticker: SMR
name: "NuScale Power Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -2.42
quant_composite_score: 48.79
market_cap: 1037659224.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -18.46
s5_sv_pct: 35.37
s5_dtc: 2.88
s5_pc_vol: 0.33
s5_em_5d_pct: 13.95
s5_div: 0.467
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
tags:
- pillar/energy_materials
- etf/ura
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 464f11f6ab8482d93e9a50062da9d221d7b40f9d0592a16461f3bbd0ca6e2f8a
---

# NuScale Power Corporation (SMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -2.42 / 48.79 |
| Market Cap | $1.04B (Sweet Spot $2B-$80B: No) |
| Price | 3.48 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.583 / 0.604 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9354 / 1.1554 / 0.810 |
| Primary 0.45d Spread / OI / DTE | 25.64% / 2089 / 46 |
| 25d Skew Norm / 5d Delta | 0.0010 / N/A |
| 25d Call Wing (Spread / OI) | 18.18% / 3531.0 |
| 25d Put Wing (Spread / OI) | 33.33% / 2869.0 |
| Risk Note |  | convexity_gate: spread 25.6% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: URA (1.68%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[OKLO]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.46 | 35.37% | 2.88 | 0.3298 | 13.95% | 0.4671 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[OKLO]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $8.59 sits 146% above current price $3.48 for SMR (16 analysts)
- **[medium] `sentiment_price_divergence`:** SMR sentiment reads bearish (-0.22) while the share price rose 7.1% on Nov 27
- **[medium] `options_oi_wall_concentration`:** SMR has a large put open-interest wall at the $2.50 strike for 2026-12-11: 22,399 contracts, 17% of all put open interest. Large walls often act as reference levels into expiry.
<!-- STAGE5_END -->
