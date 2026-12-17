---
ticker: PSN
name: "Parsons Corporation"
pillar: DEFENSE
tier: NEUTRAL
net_score: -2.58
quant_composite_score: 48.71
market_cap: 6371389430.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 43.75
s5_sv_pct: 60.54
s5_dtc: 5.77
s5_pc_vol: 0.188
s5_em_5d_pct: 5.84
s5_div: -0.088
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: cad2f93d47467b1f4408216a735abad25eb965f8fb9d813524efca060f029959
---

# Parsons Corporation (PSN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -2.58 / 48.71 |
| Market Cap | $6.37B (Sweet Spot $2B-$80B: Yes) |
| Price | 60.37 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.450 / 0.471 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 29 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (1.81%), SHLD (1.05%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[LDOS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 43.75 | 60.54% | 5.77 | 0.1884 | 5.84% | -0.0883 | 0.0 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** PSN price down 2.0% with lower than average volume (603.44K vs 1.01M average, 0.6x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** PSN price down 3.1% with lower than average volume (575.84K vs 1.01M average, 0.6x), weak move that may not be sustainable
- **[high] `short_volume_ratio_spike`:** Short selling pressure on PSN surged to 508% of volume, well above its 20-day avg of 25%
<!-- STAGE5_END -->
