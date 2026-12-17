---
ticker: ONTO
name: "Onto Innovation Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -54.08
quant_composite_score: 22.96
market_cap: 8458697419.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 23.99
s5_sv_pct: 41.06
s5_dtc: 2.69
s5_pc_vol: 1.278
s5_em_5d_pct: 11.07
s5_div: -0.103
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: c7795bf81c163e7a9fb06472635e2b9e8af5d3699adfe918828ba7b8bc63c5a2
---

# Onto Innovation Inc. (ONTO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -54.08 / 22.96 |
| Market Cap | $8.46B (Sweet Spot $2B-$80B: Yes) |
| Price | 172.33 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.316 / 0.831 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6949 / 0.9711 / 0.716 |
| Primary 0.45d Spread / OI / DTE | 21.01% / 86 / 29 |
| 25d Skew Norm / 5d Delta | 0.1550 / -0.0059 |
| 25d Call Wing (Spread / OI) | 35.29% / 24.0 |
| 25d Put Wing (Spread / OI) | 32.06% / 49.0 |
| Risk Note |  | convexity_gate: spread 21.0%; OI 86 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.89%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-07T02:09Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 45% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Customer Concentration | 25.0% |
| Primary Risk | Structural margin erosion (gross margin down 250bps to 49.7%) driven by inventory write-downs and restructuring, combined with China export control headwinds, threatens the high-margin profile despite low dilution (Rule a not applicable as psfv_carveout is false). |
| Tribunal Summary | Onto Innovation is experiencing a clear margin compression event, with gross margins falling from 52.2% to 49.7% due to excess inventory write-downs and restructuring costs, signaling operational inefficiency or demand softness in key segments. While revenue grew slightly (2%), the quality of earnings is deteriorating, with net income dropping significantly from $201M to $136M. The company faces structural headwinds from U.S. export controls reducing China sales, a key market for semiconductor equipment. Although dilution is minimal (1% YoY), the combination of margin erosion, China exposure,  |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 23.99 | 41.06% | 2.69 | 1.2779 | 11.07% | -0.1026 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $325.25 was 85% above ONTO's recorded price of $175.66 (12 analysts)
- **[medium] `price_sentiment_divergence`:** ONTO price up 6.4% with significantly lower volume (0 vs 772.43K average, 0.0x), weak move that may not be sustainable
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on ONTO surged to 26% of volume, well above its 20-day avg of 17%
<!-- STAGE5_END -->
