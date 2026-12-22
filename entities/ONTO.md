---
ticker: ONTO
name: "Onto Innovation Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -23.14
quant_composite_score: 38.43
market_cap: 9246009591.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 22.65
s5_sv_pct: 36.74
s5_dtc: 2.69
s5_pc_vol: 0.171
s5_em_5d_pct: 9.9
s5_div: -0.029
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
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
wiki_state_hash: 0de0adf847060d343330a0564ed51526cc1dff61d40c16d110893a51505d9c1f
---

# Onto Innovation Inc. (ONTO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -23.14 / 38.43 |
| Market Cap | $9.25B (Sweet Spot $2B-$80B: Yes) |
| Price | 188.37 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.504 / 0.704 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7460 / 0.9119 / 0.818 |
| Primary 0.45d Spread / OI / DTE | 18.69% / 3 / 59 |
| 25d Skew Norm / 5d Delta | 0.0753 / -0.0797 |
| 25d Call Wing (Spread / OI) | 16.51% / 2.0 |
| 25d Put Wing (Spread / OI) | 30.77% / 0.0 |
| Risk Note |  | convexity_gate: OI 3 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-18 (days: 58, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 22.65 | 36.74% | 2.69 | 0.1709 | 9.9% | -0.0288 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $318.58 was 64% above ONTO's recorded price of $194.26 (12 analysts)
- **[medium] `mention_anomaly`:** ONTO experiencing significant mention volume spike: 11 mentions (2.0σ above its recent baseline)
- **[medium] `price_sentiment_divergence`:** ONTO price up 10.6% with significantly lower volume (0 vs 845.38K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
