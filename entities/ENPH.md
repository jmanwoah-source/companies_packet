---
ticker: ENPH
name: "Enphase Energy, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 16.22
quant_composite_score: 58.11
market_cap: 2895030320.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -12.67
s5_sv_pct: 38.75
s5_dtc: 4.58
s5_pc_vol: 0.302
s5_em_5d_pct: 10.65
s5_div: 0.082
s5_wc_mat: 0.097
s5_updated: "2026-12-10"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: e3489a21cfbe602db57245b569322c45971c583e0641bb217050324c4af37088
---

# Enphase Energy, Inc. (ENPH)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 16.22 / 58.11 |
| Market Cap | $2.90B (Sweet Spot $2B-$80B: Yes) |
| Price | 21.88 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.383 / 0.244 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.7915 / 0.6669 / 1.187 |
| Primary 0.45d Spread / OI / DTE | 18.87% / 2405 / 36 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 106.38% / 1532.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 54, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.32%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[BE]], [[SEDG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -12.67 | 38.75% | 4.58 | 0.3018 | 10.65% | 0.0816 | 0.097 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.46 was 85% above ENPH's recorded price of $20.68 (25 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ENPH surged to 225% of volume, well above its 20-day avg of 15%
- **[medium] `sentiment_price_divergence`:** ENPH sentiment reads bullish (0.56) while the share price fell 2.6% on Dec 9
<!-- STAGE5_END -->
