---
ticker: CRUS
name: "Cirrus Logic, Inc."
pillar: NEXTGEN_COMPUTE
tier: GOLDEN
net_score: 78.52
quant_composite_score: 89.26
market_cap: 6052012388.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 11.31
s5_sv_pct: 70.3
s5_dtc: 4.26
s5_pc_vol: 0.304
s5_em_5d_pct: 5.43
s5_div: 0.186
s5_wc_mat: null
s5_updated: "2026-12-03"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/golden
- gate/note_convexity
- signal/sympathy_lag
wiki_state_hash: 7763055dacb3f221324c1f61f2d33fec327b2c1625928b3dad77f1b9977aff04
---

# Cirrus Logic, Inc. (CRUS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 78.52 / 89.26 |
| Market Cap | $6.05B (Sweet Spot $2B-$80B: Yes) |
| Price | 121.38 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.900 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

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
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[SWKS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 11.31 | 70.3% | 4.26 | 0.3043 | 5.43% | 0.1864 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SWKS]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on CRUS surged to 46% of volume, well above its 20-day avg of 20%
- **[medium] `sentiment_price_divergence`:** CRUS sentiment reads bearish (-0.43) while the share price rose 3.0% on Nov 27
- **[medium] `price_sentiment_divergence`:** CRUS price up 3.0% with significantly lower volume (296.53K vs 690.45K average, 0.4x), weak move that may not be sustainable
<!-- STAGE5_END -->
