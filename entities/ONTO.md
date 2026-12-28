---
ticker: ONTO
name: "Onto Innovation Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -37.49
quant_composite_score: 31.25
market_cap: 8281503096.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 8.03
s5_sv_pct: 45.93
s5_dtc: 3.75
s5_pc_vol: 3.026
s5_em_5d_pct: 9.01
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 25160ebcbf7eb1e7edea8d8ed289e395a773d83d9fc9945e52c2ea5f30b088c4
---

# Onto Innovation Inc. (ONTO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -37.49 / 31.25 |
| Market Cap | $8.28B (Sweet Spot $2B-$80B: Yes) |
| Price | 168.72 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.418 / 0.753 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7133 / 0.7969 / 0.895 |
| Primary 0.45d Spread / OI / DTE | 20.74% / 3 / 53 |
| 25d Skew Norm / 5d Delta | 0.1556 / 0.0184 |
| 25d Call Wing (Spread / OI) | 43.81% / 4.0 |
| 25d Put Wing (Spread / OI) | 19.21% / 64.0 |
| Risk Note |  | convexity_gate: spread 20.7%; OI 3 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-18 (days: 52, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.04%)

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
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CAMT]], [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.03 | 45.93% | 3.75 | 3.0263 | 9.01% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $319.00 was 89% above ONTO's recorded price of $168.72 (12 analysts)
- **[high] `volume_drop_anomaly`:** ONTO shows unusual volume drop: 202.90K vs 791.18K average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** ONTO price down 8.1% with lower than average volume (583.70K vs 837.91K average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
