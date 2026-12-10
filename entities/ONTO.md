---
ticker: ONTO
name: "Onto Innovation Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -50.37
quant_composite_score: 24.82
market_cap: 9268588369.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -25.08
s5_sv_pct: 56.26
s5_dtc: 2.69
s5_pc_vol: 1.19
s5_em_5d_pct: 11.0
s5_div: 0.108
s5_wc_mat: null
s5_updated: "2026-12-10"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 02bf70c841a79a5c14e90501bc5599a9537ae28700c65d1f4bc615a69f3bd2c4
---

# Onto Innovation Inc. (ONTO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -50.37 / 24.82 |
| Market Cap | $9.27B (Sweet Spot $2B-$80B: Yes) |
| Price | 188.83 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.338 / 0.809 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8171 / 0.9673 / 0.845 |
| Primary 0.45d Spread / OI / DTE | 19.05% / 14 / 36 |
| 25d Skew Norm / 5d Delta | 0.0847 / N/A |
| 25d Call Wing (Spread / OI) | 32.97% / 39.0 |
| 25d Put Wing (Spread / OI) | 23.45% / 253.0 |
| Risk Note |  | convexity_gate: spread 19.0%; OI 14 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -25.08 | 56.26% | 2.69 | 1.1895 | 11.0% | 0.1083 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $325.25 was 80% above ONTO's recorded price of $180.40 (12 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ONTO surged to 123% of volume, well above its 20-day avg of 17%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ONTO surged to 159% of volume, well above its 20-day avg of 18%
<!-- STAGE5_END -->
