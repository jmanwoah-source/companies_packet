---
ticker: MRCY
name: "Mercury Systems, Inc."
pillar: DEFENSE
tier: EMERGING_EDGE
net_score: 55.15
quant_composite_score: 77.58
market_cap: 4591096992.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 36.05
s5_sv_pct: 57.14
s5_dtc: 5.35
s5_pc_vol: 0.179
s5_em_5d_pct: 7.15
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
- signal/skew_extreme
wiki_state_hash: fe6d69f800030706affda38793ba0f04bd8efbe6f4446f734f44c36b205dfb04
---

# Mercury Systems, Inc. (MRCY)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 55.15 / 77.58 |
| Market Cap | $4.59B (Sweet Spot $2B-$80B: Yes) |
| Price | 75.36 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.805 / 0.278 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 60, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (1.60%), SHLD (0.71%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[KRMN]], [[KTOS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 36.05 | 57.14% | 5.35 | 0.1793 | 7.15% | None | 0.0 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** MRCY 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `sentiment_price_divergence`:** MRCY sentiment reads bearish (-0.25) while the share price rose 6.4% on Dec 1
- **[medium] `analyst_target_divergence`:** Analyst mean target $105.92 sits 29% above current price $81.95 for MRCY (12 analysts)
<!-- STAGE5_END -->
