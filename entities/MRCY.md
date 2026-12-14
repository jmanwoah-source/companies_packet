---
ticker: MRCY
name: "Mercury Systems, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 63.69
quant_composite_score: 81.85
market_cap: 5550012420.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 57.49
s5_dtc: 10.9
s5_pc_vol: 0.0
s5_em_5d_pct: 7.22
s5_div: -0.205
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: d544d515a8751fd857fd73a9c4d3e48eb24577484f91fddc23e4361df92975a0
---

# Mercury Systems, Inc. (MRCY)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 63.69 / 81.85 |
| Market Cap | $5.55B (Sweet Spot $2B-$80B: Yes) |
| Price | 91.10 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.865 / 0.225 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5245 / 0.5508 / 0.952 |
| Primary 0.45d Spread / OI / DTE | 52.38% / 8 / 32 |
| 25d Skew Norm / 5d Delta | -0.0036 / -0.1930 |
| 25d Call Wing (Spread / OI) | 150.00% / 36.0 |
| 25d Put Wing (Spread / OI) | 116.83% / 2.0 |
| Risk Note |  | convexity_gate: spread 52.4%; OI 8 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (1.82%), SHLD (0.92%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[KRMN]], [[KTOS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 57.49% | 10.9 | 0.0 | 7.22% | -0.205 | 0.0 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** MRCY put/call volume ratio fell to the 2nd percentile of its 1-year range (0.00): call activity is unusually dominant relative to this stock's own history.
- **[medium] `options_pc_ratio_extreme`:** MRCY put/call volume ratio fell to the 2nd percentile of its 1-year range (0.00): call activity is unusually dominant relative to this stock's own history.
- **[high] `short_volume_ratio_spike`:** Short selling pressure on MRCY surged to 148% of volume, well above its 20-day avg of 20%
<!-- STAGE5_END -->
