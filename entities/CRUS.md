---
ticker: CRUS
name: "Cirrus Logic, Inc."
pillar: NEXTGEN_COMPUTE
tier: GOLDEN
net_score: 86.71
quant_composite_score: 93.36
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
s5_d30: -10.44
s5_sv_pct: 56.34
s5_dtc: 4.26
s5_pc_vol: 0.12
s5_em_5d_pct: 5.64
s5_div: 0.215
s5_wc_mat: null
s5_updated: "2026-12-01"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/golden
- gate/note_low_liq
wiki_state_hash: 9ec7786c531f817f9569cb0a95569e411334a4753ac52c302f1df9876af83aa5
---

# Cirrus Logic, Inc. (CRUS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 86.71 / 93.36 |
| Market Cap | $6.05B (Sweet Spot $2B-$80B: Yes) |
| Price | 121.38 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.123 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3124 / 0.4606 / 0.678 |
| Primary 0.45d Spread / OI / DTE | 58.82% / 18 / 45 |
| 25d Skew Norm / 5d Delta | 0.0442 / N/A |
| 25d Call Wing (Spread / OI) | 194.37% / 28.0 |
| 25d Put Wing (Spread / OI) | 74.51% / 9.0 |
| Risk Note |  | convexity_gate: spread 58.8%; OI 18 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[SWKS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.44 | 56.34% | 4.26 | 0.12 | 5.64% | 0.215 | None |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on CRUS surged to 46% of volume, well above its 20-day avg of 20%
- **[medium] `sentiment_price_divergence`:** CRUS sentiment reads bearish (-0.43) while the share price rose 3.0% on Nov 27
- **[medium] `price_sentiment_divergence`:** CRUS price up 3.0% with significantly lower volume (296.53K vs 690.45K average, 0.4x), weak move that may not be sustainable
<!-- STAGE5_END -->
