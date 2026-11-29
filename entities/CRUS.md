---
ticker: CRUS
name: "Cirrus Logic, Inc."
pillar: NEXTGEN_COMPUTE
tier: EMERGING_EDGE
net_score: 75.77
quant_composite_score: 87.88
market_cap: 6052012388.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.03
s5_sv_pct: 84.01
s5_dtc: 4.26
s5_pc_vol: 0.233
s5_em_5d_pct: 5.98
s5_div: 0.148
s5_wc_mat: null
s5_updated: "2026-11-29"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/retail_crowded
wiki_state_hash: 1ca12dd3ed16ded11168583444f1d5934e554201280fe0e3a9dcabb4133c370d
---

# Cirrus Logic, Inc. (CRUS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 75.77 / 87.88 |
| Market Cap | $6.05B (Sweet Spot $2B-$80B: Yes) |
| Price | 121.38 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.890 / 0.048 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3450 / 0.4416 / 0.781 |
| Primary 0.45d Spread / OI / DTE | 28.57% / 1 / 48 |
| 25d Skew Norm / 5d Delta | 0.2623 / N/A |
| 25d Call Wing (Spread / OI) | 108.57% / 0.0 |
| 25d Put Wing (Spread / OI) | 40.78% / 9.0 |
| Risk Note |  | convexity_gate: spread 28.6%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (3.50%), QTUM (1.13%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | No bull traps detected. Strong balance sheet, no dilution, no customer concentration risks, and no inventory stalls identified in the 10-K. |
| Tribunal Summary | Clean CALL setup. Fortress balance sheet (AltmanZ 11.24). No dilution, churn, or margin compression risks. Share buybacks support thesis. Low risk of thesis failure. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[SWKS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.03 | 84.01% | 4.26 | 0.2326 | 5.98% | 0.1479 | None |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on CRUS surged to 46% of volume, well above its 20-day avg of 20%
- **[medium] `sentiment_price_divergence`:** CRUS sentiment reads bearish (-0.43) while the share price rose 3.0% on Nov 27
- **[medium] `price_sentiment_divergence`:** CRUS price up 3.0% with significantly lower volume (296.53K vs 690.45K average, 0.4x), weak move that may not be sustainable
<!-- STAGE5_END -->
