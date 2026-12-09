---
ticker: FTAI
name: "FTAI Aviation Ltd."
pillar: DEFENSE
tier: NEUTRAL
net_score: -83.35
quant_composite_score: 8.33
market_cap: 18319214680.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -5.36
s5_sv_pct: 58.62
s5_dtc: 3.29
s5_pc_vol: 0.323
s5_em_5d_pct: 9.07
s5_div: 0.084
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: c2ce77023c837466b0e6ac2fafde0b557a5e3d83811f3abae1a29835ddfd1218
---

# FTAI Aviation Ltd. (FTAI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -83.35 / 8.33 |
| Market Cap | $18.32B (Sweet Spot $2B-$80B: Yes) |
| Price | 179.14 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.131 / 1.150 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6364 / 0.7083 / 0.898 |
| Primary 0.45d Spread / OI / DTE | 22.42% / 619 / 37 |
| 25d Skew Norm / 5d Delta | 0.0025 / -0.0808 |
| 25d Call Wing (Spread / OI) | 34.86% / 537.0 |
| 25d Put Wing (Spread / OI) | 44.96% / 160.0 |
| Risk Note |  | convexity_gate: spread 22.4% |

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
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.36 | 58.62% | 3.29 | 0.3227 | 9.07% | 0.0837 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $332.92 was 90% above FTAI's recorded price of $175.03 (12 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on FTAI surged to 64% of volume, well above its 20-day avg of 20%
- **[medium] `sentiment_price_divergence`:** FTAI sentiment reads bearish (-0.25) while the share price rose 5.6% on Dec 8
<!-- STAGE5_END -->
