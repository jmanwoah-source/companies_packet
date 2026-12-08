---
ticker: MRCY
name: "Mercury Systems, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 68.07
quant_composite_score: 84.03
market_cap: 5283782406.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 18.22
s5_sv_pct: 56.98
s5_dtc: 5.35
s5_pc_vol: 0.185
s5_em_5d_pct: 7.84
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 715b73c20035730e6fdf4914c25c5995c883232f6471edd748cef2c9a724805f
---

# Mercury Systems, Inc. (MRCY)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 68.07 / 84.03 |
| Market Cap | $5.28B (Sweet Spot $2B-$80B: Yes) |
| Price | 86.73 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.920 / 0.214 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5620 / 0.6849 / 0.821 |
| Primary 0.45d Spread / OI / DTE | 70.59% / 39 / 38 |
| 25d Skew Norm / 5d Delta | 0.1046 / -0.2776 |
| 25d Call Wing (Spread / OI) | 172.60% / 36.0 |
| 25d Put Wing (Spread / OI) | 121.65% / 2.0 |
| Risk Note |  | convexity_gate: spread 70.6%; OI 39 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (1.66%), SHLD (0.90%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[KRMN]], [[KTOS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 18.22 | 56.98% | 5.35 | 0.1852 | 7.84% | None | 0.0 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on MRCY surged to 360% of volume, well above its 20-day avg of 18%
- **[medium] `options_pc_ratio_extreme`:** MRCY put/call volume ratio fell to the 2nd percentile of its 1-year range (0.00): call activity is unusually dominant relative to this stock's own history.
- **[medium] `options_pc_ratio_extreme`:** MRCY put/call volume ratio fell to the 2nd percentile of its 1-year range (0.00): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
