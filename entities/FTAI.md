---
ticker: FTAI
name: "FTAI Aviation Ltd."
pillar: DEFENSE
tier: MIRAGE_SHORT
net_score: -84.52
quant_composite_score: 7.74
market_cap: 16933564580.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "CLEAN_SHORT"
s5_d30: -23.11
s5_sv_pct: 42.74
s5_dtc: 3.29
s5_pc_vol: 0.207
s5_em_5d_pct: 8.94
s5_div: 0.051
s5_wc_mat: null
s5_updated: "2026-12-03"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/note_low_liq
- action/clean_short
wiki_state_hash: 9a3b5d47775f0307cca8303e5ad779c22180594f60aca43ba779e8a547179689
---

# FTAI Aviation Ltd. (FTAI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -84.52 / 7.74 |
| Market Cap | $16.93B (Sweet Spot $2B-$80B: Yes) |
| Price | 165.59 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.124 / 1.177 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6067 / 1.0135 / 0.599 |
| Primary 0.45d Spread / OI / DTE | 66.14% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.0158 / -0.0287 |
| 25d Call Wing (Spread / OI) | 138.86% / 0.0 |
| 25d Put Wing (Spread / OI) | 107.89% / 0.0 |
| Risk Note |  | convexity_gate: spread 66.1%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 13146 chars / No |
| Primary Risk | High AltmanZ (4.31) and strong 2027 EBITDA/FCF guidance create a fundamental floor. Fortress balance sheet and positive cash flow trajectory are direct bear-trap risks for a PUT. |
| Tribunal Summary | FTAI exhibits fortress balance sheet (Z=4.31) and positive operational inflection. Management guides for substantial EBITDA growth in 2027 with improving FCF conversion. The lack of distress signals and strong liquidity cushion significantly increases the risk of a short squeeze or valuation rebound, invalidating the bearish PUT thesis. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `CLEAN_SHORT` | **Signal Hubs:** [[HUB_SIGNAL_CLEAN_SHORT]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -23.11 | 42.74% | 3.29 | 0.2074 | 8.94% | 0.0514 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $332.92 sat 87% above FTAI's price of $177.87 when this signal was computed (12 analysts)
- **[medium] `mention_anomaly`:** FTAI experiencing significant mention volume spike: 24 mentions (2.1σ above its recent baseline)
- **[medium] `price_sentiment_divergence`:** FTAI price up 2.7% with significantly lower volume (449.07K vs 1.49M average, 0.3x), weak move that may not be sustainable
<!-- STAGE5_END -->
