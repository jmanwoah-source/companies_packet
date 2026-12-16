---
ticker: ONTO
name: "Onto Innovation Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -18.1
quant_composite_score: 40.95
market_cap: 8458697419.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 6.54
s5_sv_pct: 52.21
s5_dtc: 2.69
s5_pc_vol: 0.383
s5_em_5d_pct: 10.86
s5_div: -0.047
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/sympathy_lag
wiki_state_hash: 65535a6cc352568b76bf278c5cc0e1149a4022cb732bae4c4cc9b717dd8aa677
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
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.532 / 0.688 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8043 / 0.9411 / 0.855 |
| Primary 0.45d Spread / OI / DTE | 13.65% / 32 / 30 |
| 25d Skew Norm / 5d Delta | 0.0952 / -0.0657 |
| 25d Call Wing (Spread / OI) | 44.90% / 87.0 |
| 25d Put Wing (Spread / OI) | 30.14% / 165.0 |
| Risk Note |  | convexity_gate: OI 32 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.54 | 52.21% | 2.69 | 0.3831 | 10.86% | -0.0468 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[KLAC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $325.25 was 96% above ONTO's recorded price of $165.15 (12 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on ONTO surged to 26% of volume, well above its 20-day avg of 17%
- **[medium] `price_sentiment_divergence`:** ONTO price down 3.9% with significantly lower volume (0 vs 836.60K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
