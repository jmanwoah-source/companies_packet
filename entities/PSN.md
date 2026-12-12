---
ticker: PSN
name: "Parsons Corporation"
pillar: DEFENSE
tier: NEUTRAL
net_score: 11.71
quant_composite_score: 55.86
market_cap: 6371389430.0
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
s5_sv_pct: 77.85
s5_dtc: 5.77
s5_pc_vol: 0.026
s5_em_5d_pct: 6.39
s5_div: -0.103
s5_wc_mat: null
s5_updated: "2026-12-11"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
wiki_state_hash: 4e628a8796691c4ad0a0a7ee491fa959c4988599aa1d83d292dc69505ce07f04
---

# Parsons Corporation (PSN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 11.71 / 55.86 |
| Market Cap | $6.37B (Sweet Spot $2B-$80B: Yes) |
| Price | 60.37 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.550 / 0.450 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 35 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 157.45% / 0.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 60, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (1.81%), SHLD (1.05%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[LDOS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 77.85% | 5.77 | 0.0263 | 6.39% | -0.1029 | None |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on PSN surged to 508% of volume, well above its 20-day avg of 25%
- **[medium] `sentiment_price_divergence`:** PSN sentiment reads bearish (-0.25) while the share price rose 1.9% on Dec 8
- **[high] `short_volume_ratio_spike`:** Short selling pressure on PSN surged to 260% of volume, well above its 20-day avg of 26%
<!-- STAGE5_END -->
