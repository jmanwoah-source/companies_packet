---
ticker: ONTO
name: "Onto Innovation Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -48.46
quant_composite_score: 25.77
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
s5_d30: -24.49
s5_sv_pct: 30.01
s5_dtc: 2.09
s5_pc_vol: 2.196
s5_em_5d_pct: 11.07
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-08"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: ec39bdd99a0fef04b5e23f3d47a334d8f5017805f34bbf5434490ea668a51db6
---

# Onto Innovation Inc. (ONTO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -48.46 / 25.77 |
| Market Cap | $9.27B (Sweet Spot $2B-$80B: Yes) |
| Price | 188.83 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.363 / 0.812 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7797 / 1.0557 / 0.739 |
| Primary 0.45d Spread / OI / DTE | 27.94% / 22 / 38 |
| 25d Skew Norm / 5d Delta | 0.1762 / -0.0033 |
| 25d Call Wing (Spread / OI) | 69.47% / 45.0 |
| 25d Put Wing (Spread / OI) | 29.24% / 144.0 |
| Risk Note |  | convexity_gate: spread 27.9%; OI 22 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -24.49 | 30.01% | 2.09 | 2.1963 | 11.07% | None | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[KLAC]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** ONTO sentiment reads bullish (0.50) while the share price fell 0.5% on Dec 7
- **[medium] `analyst_target_divergence`:** Analyst mean target $329.00 was 84% above ONTO's recorded price of $178.15 (12 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ONTO surged to 135% of volume, well above its 20-day avg of 18%
<!-- STAGE5_END -->
