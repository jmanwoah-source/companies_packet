---
ticker: ONTO
name: "Onto Innovation Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -38.97
quant_composite_score: 30.52
market_cap: 8757620806.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 61.63
s5_dtc: 2.09
s5_pc_vol: 0.318
s5_em_5d_pct: 12.99
s5_div: 0.131
s5_wc_mat: null
s5_updated: "2026-11-29"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 9085dafe45a42845275b95ad9571d85b80db67a9b6fda2ef875e0b34dc6c2ecc
---

# Onto Innovation Inc. (ONTO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -38.97 / 30.52 |
| Market Cap | $8.76B (Sweet Spot $2B-$80B: Yes) |
| Price | 178.42 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.405 / 0.755 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7934 / 1.2632 / 0.628 |
| Primary 0.45d Spread / OI / DTE | 20.93% / 73 / 46 |
| 25d Skew Norm / 5d Delta | 0.1240 / N/A |
| 25d Call Wing (Spread / OI) | 22.52% / 36.0 |
| 25d Put Wing (Spread / OI) | 14.95% / 116.0 |
| Risk Note |  | convexity_gate: spread 20.9%; OI 73 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.96%)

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
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 61.63% | 2.09 | 0.3182 | 12.99% | 0.1312 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $329.00 sits 84% above current price $178.42 for ONTO (12 analysts)
- **[medium] `price_sentiment_divergence`:** ONTO price up 3.6% with significantly lower volume (313.13K vs 1.15M average, 0.3x), weak move that may not be sustainable
- **[high] `volume_drop_anomaly`:** ONTO shows unusual volume drop: 313.13K vs 1.15M average (0.3x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
