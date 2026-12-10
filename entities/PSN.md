---
ticker: PSN
name: "Parsons Corporation"
pillar: DEFENSE
tier: NEUTRAL
net_score: -1.91
quant_composite_score: 49.04
market_cap: 6183530010.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 77.09
s5_dtc: 5.77
s5_pc_vol: 0.162
s5_em_5d_pct: 5.57
s5_div: -0.086
s5_wc_mat: null
s5_updated: "2026-12-10"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/sympathy_lag
wiki_state_hash: 6b79d04a7d6c35ad93271b336fad74e88c1869b86c2d0484d2bb930d71223fcc
---

# Parsons Corporation (PSN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -1.91 / 49.04 |
| Market Cap | $6.18B (Sweet Spot $2B-$80B: Yes) |
| Price | 58.59 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.468 / 0.484 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 36 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 66.67% / 1.0 |
| 25d Put Wing (Spread / OI) | 110.45% / 0.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (1.66%), SHLD (1.03%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[LDOS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 77.09% | 5.77 | 0.1619 | 5.57% | -0.0857 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LDOS]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on PSN surged to 508% of volume, well above its 20-day avg of 25%
- **[medium] `sentiment_price_divergence`:** PSN sentiment reads bearish (-0.25) while the share price rose 1.9% on Dec 8
- **[high] `short_volume_ratio_spike`:** Short selling pressure on PSN surged to 260% of volume, well above its 20-day avg of 26%
<!-- STAGE5_END -->
