---
ticker: ONTO
name: "Onto Innovation Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -26.36
quant_composite_score: 36.82
market_cap: 8281503096.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 20.06
s5_sv_pct: 45.93
s5_dtc: 3.75
s5_pc_vol: 3.026
s5_em_5d_pct: 9.01
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: d6ec7663e4a1465e071b7b647f4002ae21010fc2919c99442113e097c60a2aad
---

# Onto Innovation Inc. (ONTO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -26.36 / 36.82 |
| Market Cap | $8.28B (Sweet Spot $2B-$80B: Yes) |
| Price | 168.72 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.501 / 0.730 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7118 / 0.7954 / 0.895 |
| Primary 0.45d Spread / OI / DTE | 24.81% / 3 / 57 |
| 25d Skew Norm / 5d Delta | 0.0221 / -0.0550 |
| 25d Call Wing (Spread / OI) | 43.48% / 13.0 |
| 25d Put Wing (Spread / OI) | 38.10% / 0.0 |
| Risk Note |  | convexity_gate: spread 24.8%; OI 3 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-18 (days: 54, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[CAMT]], [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 20.06 | 45.93% | 3.75 | 3.0263 | 9.01% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $319.00 was 89% above ONTO's recorded price of $168.72 (12 analysts)
- **[high] `volume_drop_anomaly`:** ONTO shows unusual volume drop: 202.90K vs 791.18K average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** ONTO price down 8.1% with lower than average volume (583.70K vs 837.91K average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
