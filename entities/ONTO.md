---
ticker: ONTO
name: "Onto Innovation Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -51.69
quant_composite_score: 24.16
market_cap: 8757620806.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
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
- gate/note_convexity
- liquidity/thin_risk
wiki_state_hash: 40747558a63fa6e03a6766624320d740fe9fce363e8dbbfc287f42b8ab2ba4e2
---

# Onto Innovation Inc. (ONTO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -51.69 / 24.16 |
| Market Cap | $8.76B (Sweet Spot $2B-$80B: Yes) |
| Price | 178.42 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.317 / 0.803 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7841 / 1.2632 / 0.621 |
| Primary 0.45d Spread / OI / DTE | 17.93% / 12 / 48 |
| 25d Skew Norm / 5d Delta | 0.2566 / N/A |
| 25d Call Wing (Spread / OI) | 38.85% / 40.0 |
| 25d Put Wing (Spread / OI) | 27.49% / 6.0 |
| Risk Note |  | convexity_gate: OI 12 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-09 (days: -19, tag: CLEAN_WINDOW)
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
