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
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 72.61
s5_dtc: 5.77
s5_pc_vol: 0.016
s5_em_5d_pct: 5.09
s5_div: -0.08
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
wiki_state_hash: d2624e4a4ba1bdaeefafe4a1b3f1fcc846dd0de7bc1e13bef49fe4dc4fd70731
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
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.550 / 0.450 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (1.81%), SHLD (1.05%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[LDOS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 72.61% | 5.77 | 0.0159 | 5.09% | -0.08 | 0.0 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** PSN price down 3.1% with lower than average volume (575.84K vs 1.01M average, 0.6x), weak move that may not be sustainable
- **[high] `short_volume_ratio_spike`:** Short selling pressure on PSN surged to 508% of volume, well above its 20-day avg of 25%
- **[medium] `sentiment_price_divergence`:** PSN sentiment reads bearish (-0.25) while the share price rose 1.9% on Dec 8
<!-- STAGE5_END -->
