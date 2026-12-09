---
ticker: MRCY
name: "Mercury Systems, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 64.44
quant_composite_score: 82.22
market_cap: 5283782406.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.77
s5_sv_pct: 61.76
s5_dtc: 5.35
s5_pc_vol: 0.105
s5_em_5d_pct: 7.42
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-09"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 5155c0ed00cabc169b358a6384af7fce02b06b9357e2ad0b5fdda2b77ba858aa
---

# Mercury Systems, Inc. (MRCY)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 64.44 / 82.22 |
| Market Cap | $5.28B (Sweet Spot $2B-$80B: Yes) |
| Price | 86.73 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.904 / 0.254 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4959 / 0.6322 / 0.784 |
| Primary 0.45d Spread / OI / DTE | 66.67% / 8 / 37 |
| 25d Skew Norm / 5d Delta | 0.1894 / N/A |
| 25d Call Wing (Spread / OI) | 165.96% / 36.0 |
| 25d Put Wing (Spread / OI) | 98.04% / 40.0 |
| Risk Note |  | convexity_gate: spread 66.7%; OI 8 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (1.66%), SHLD (0.90%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[KRMN]], [[KTOS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.77 | 61.76% | 5.35 | 0.1053 | 7.42% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[KTOS]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on MRCY surged to 217% of volume, well above its 20-day avg of 20%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on MRCY surged to 360% of volume, well above its 20-day avg of 18%
- **[medium] `options_pc_ratio_extreme`:** MRCY put/call volume ratio fell to the 2nd percentile of its 1-year range (0.00): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
