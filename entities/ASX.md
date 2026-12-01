---
ticker: ASX
name: "ASE Technology Holding Co., Ltd."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -46.29
quant_composite_score: 26.86
market_cap: 69185360228.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 48.37
s5_dtc: 1.0
s5_pc_vol: 0.262
s5_em_5d_pct: 10.38
s5_div: -0.118
s5_wc_mat: null
s5_updated: "2026-12-01"
tags:
- pillar/semi_subsystems
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: cd13413e166bf75e1fcca342feb0c79189d6e7124f127c4748c505fc66a550b4
---

# ASE Technology Holding Co., Ltd. (ASX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -46.29 / 26.86 |
| Market Cap | $69.19B (Sweet Spot $2B-$80B: Yes) |
| Price | 31.34 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.375 / 0.801 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6269 / 1.4505 / 0.432 |
| Primary 0.45d Spread / OI / DTE | 22.22% / 916 / 45 |
| 25d Skew Norm / 5d Delta | 0.1673 / N/A |
| 25d Call Wing (Spread / OI) | 19.35% / 338.0 |
| 25d Put Wing (Spread / OI) | 27.27% / 1576.0 |
| Risk Note |  | convexity_gate: spread 22.2% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AMKR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 48.37% | 1.0 | 0.2623 | 10.38% | -0.1177 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AMKR]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $54.94 sits 65% above current price $33.27 for ASX (2 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on ASX surged to 11% of volume, well above its 20-day avg of 7%
- **[medium] `sentiment_price_divergence`:** ASX sentiment reads bearish (-1.00) while the share price rose 6.2% on Nov 30
<!-- STAGE5_END -->
