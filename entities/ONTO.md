---
ticker: ONTO
name: "Onto Innovation Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -9.19
quant_composite_score: 45.4
market_cap: 9268588369.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -5.53
s5_sv_pct: 27.36
s5_dtc: 2.09
s5_pc_vol: 0.484
s5_em_5d_pct: 10.65
s5_div: -0.167
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
wiki_state_hash: c368735acbfb366cb15b753fdcd169d34360713e2d2325d3cd17c81042350799
---

# Onto Innovation Inc. (ONTO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -9.19 / 45.40 |
| Market Cap | $9.27B (Sweet Spot $2B-$80B: Yes) |
| Price | 188.83 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.587 / 0.665 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7941 / 1.0557 / 0.752 |
| Primary 0.45d Spread / OI / DTE | 13.62% / 20 / 39 |
| 25d Skew Norm / 5d Delta | 0.0714 / -0.1081 |
| 25d Call Wing (Spread / OI) | 42.02% / 43.0 |
| 25d Put Wing (Spread / OI) | 13.46% / 127.0 |
| Risk Note |  | convexity_gate: OI 20 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.99%)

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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.53 | 27.36% | 2.09 | 0.4845 | 10.65% | -0.1673 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $329.00 was 74% above ONTO's recorded price of $188.83 (12 analysts)
- **[medium] `price_sentiment_divergence`:** ONTO price up 4.3% with lower than average volume (676.99K vs 1.03M average, 0.7x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** ONTO sentiment reads bullish (0.50) while the share price fell 1.5% on Dec 2
<!-- STAGE5_END -->
