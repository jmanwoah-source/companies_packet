---
ticker: ONTO
name: "Onto Innovation Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -46.71
quant_composite_score: 26.65
market_cap: 8757620806.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 28.18
s5_sv_pct: 52.95
s5_dtc: 2.09
s5_pc_vol: 2.06
s5_em_5d_pct: 12.65
s5_div: 0.058
s5_wc_mat: null
s5_updated: "2026-12-01"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 6d40261da815ed04618f25424e8b2800ed619dc18decb7c931cf08834cd147b2
---

# Onto Innovation Inc. (ONTO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -46.71 / 26.65 |
| Market Cap | $8.76B (Sweet Spot $2B-$80B: Yes) |
| Price | 178.42 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.373 / 0.803 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7308 / 1.2891 / 0.567 |
| Primary 0.45d Spread / OI / DTE | 15.48% / 35 / 45 |
| 25d Skew Norm / 5d Delta | 0.1795 / N/A |
| 25d Call Wing (Spread / OI) | 22.22% / 72.0 |
| 25d Put Wing (Spread / OI) | 19.90% / 34.0 |
| Risk Note |  | convexity_gate: OI 35 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 28.18 | 52.95% | 2.09 | 2.0599 | 12.65% | 0.0583 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $329.00 sits 73% above current price $189.46 for ONTO (12 analysts)
- **[medium] `price_sentiment_divergence`:** ONTO price up 3.6% with significantly lower volume (313.13K vs 1.15M average, 0.3x), weak move that may not be sustainable
- **[high] `volume_drop_anomaly`:** ONTO shows unusual volume drop: 313.13K vs 1.15M average (0.3x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
