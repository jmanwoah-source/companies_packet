---
ticker: FTAI
name: "FTAI Aviation Ltd."
pillar: DEFENSE
tier: NEUTRAL
net_score: -88.27
quant_composite_score: 5.86
market_cap: 18319214680.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.63
s5_sv_pct: 63.02
s5_dtc: 4.38
s5_pc_vol: 0.229
s5_em_5d_pct: 8.73
s5_div: 0.256
s5_wc_mat: null
s5_updated: "2026-12-10"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: d83d40554fbb28a5d46996826eb8433bd22f62507e66a8a6780b5cdec7dc067f
---

# FTAI Aviation Ltd. (FTAI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -88.27 / 5.86 |
| Market Cap | $18.32B (Sweet Spot $2B-$80B: Yes) |
| Price | 179.14 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.025 / 1.205 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6606 / 0.7454 / 0.886 |
| Primary 0.45d Spread / OI / DTE | 12.77% / 76 / 36 |
| 25d Skew Norm / 5d Delta | 0.0798 / -0.0035 |
| 25d Call Wing (Spread / OI) | 70.13% / 117.0 |
| 25d Put Wing (Spread / OI) | 62.60% / 1280.0 |
| Risk Note |  | convexity_gate: OI 76 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 13860 chars / No |
| Primary Risk | Fortress balance sheet (Z=4.50) and management explicitly guiding for substantial EBITDA/FCF growth in 2027, creating a fundamental floor and contradicting the distress/short thesis. |
| Tribunal Summary | FTAI is not distressed. AltmanZ 4.50 indicates fortress balance sheet. Management explicitly guides for 'substantial step up' in EBITDA and 'confident' FCF growth for 2027, citing operating leverage and inventory on hand. This fundamental improvement and liquidity strength pose a severe bear-trap risk for a PUT, as the stock may re-rate higher on earnings growth rather than collapse on distress. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.63 | 63.02% | 4.38 | 0.2289 | 8.73% | 0.2555 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $332.92 was 76% above FTAI's recorded price of $189.14 (12 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on FTAI surged to 77% of volume, well above its 20-day avg of 19%
- **[medium] `sentiment_price_divergence`:** FTAI sentiment reads bullish (0.50) while the share price fell 3.2% on Dec 9
<!-- STAGE5_END -->
