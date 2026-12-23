---
ticker: ONTO
name: "Onto Innovation Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -35.42
quant_composite_score: 32.29
market_cap: 9246009591.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.75
s5_sv_pct: 48.39
s5_dtc: 2.69
s5_pc_vol: 0.357
s5_em_5d_pct: 9.62
s5_div: 0.207
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/sympathy_lag
wiki_state_hash: ab86009488929279dd083ba316f46d8146c6fd7c88edd3dcdbbdeb75f137a5a0
---

# Onto Innovation Inc. (ONTO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -35.42 / 32.29 |
| Market Cap | $9.25B (Sweet Spot $2B-$80B: Yes) |
| Price | 188.37 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.450 / 0.765 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7062 / 0.8618 / 0.819 |
| Primary 0.45d Spread / OI / DTE | 20.07% / 3 / 58 |
| 25d Skew Norm / 5d Delta | 0.1372 / 0.0601 |
| 25d Call Wing (Spread / OI) | 57.14% / 3.0 |
| 25d Put Wing (Spread / OI) | 34.09% / 0.0 |
| Risk Note |  | convexity_gate: spread 20.1%; OI 3 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-18 (days: 57, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CAMT]], [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.75 | 48.39% | 2.69 | 0.3567 | 9.62% | 0.2068 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[KLAC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $319.00 was 88% above ONTO's recorded price of $168.99 (12 analysts)
- **[medium] `price_sentiment_divergence`:** ONTO price down 8.1% with lower than average volume (583.70K vs 837.91K average, 0.7x), weak move that may not be sustainable
- **[medium] `mention_anomaly`:** ONTO experiencing significant mention volume spike: 11 mentions (2.0σ above its recent baseline)
<!-- STAGE5_END -->
