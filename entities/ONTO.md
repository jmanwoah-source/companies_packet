---
ticker: ONTO
name: "Onto Innovation Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -18.1
quant_composite_score: 40.95
market_cap: 8458697419.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -16.07
s5_sv_pct: 47.69
s5_dtc: 2.69
s5_pc_vol: 0.472
s5_em_5d_pct: 11.13
s5_div: -0.038
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 27f85c8dfa2b9ac1d498f36cd28f57212e2f197d809e9d64b3a652554ae2cb80
---

# Onto Innovation Inc. (ONTO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -18.10 / 40.95 |
| Market Cap | $8.46B (Sweet Spot $2B-$80B: Yes) |
| Price | 172.33 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.532 / 0.688 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7913 / 0.9449 / 0.838 |
| Primary 0.45d Spread / OI / DTE | 20.26% / 6 / 31 |
| 25d Skew Norm / 5d Delta | 0.0593 / -0.0254 |
| 25d Call Wing (Spread / OI) | 47.19% / 87.0 |
| 25d Put Wing (Spread / OI) | 26.36% / 275.0 |
| Risk Note |  | convexity_gate: spread 20.3%; OI 6 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -16.07 | 47.69% | 2.69 | 0.4716 | 11.13% | -0.038 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $325.25 was 96% above ONTO's recorded price of $165.67 (12 analysts)
- **[medium] `price_sentiment_divergence`:** ONTO price down 3.9% with significantly lower volume (0 vs 836.60K average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** ONTO sentiment reads bearish (-0.50) while the share price rose 0.9% on Dec 9
<!-- STAGE5_END -->
