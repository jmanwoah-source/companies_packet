---
ticker: FTAI
name: "FTAI Aviation Ltd."
pillar: DEFENSE
tier: MIRAGE_SHORT
net_score: -82.68
quant_composite_score: 8.66
market_cap: 16933564580.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "CLEAN_SHORT"
s5_d30: 0.0
s5_sv_pct: 62.89
s5_dtc: 3.29
s5_pc_vol: 0.129
s5_em_5d_pct: 8.73
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-02"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/note_convexity
- action/clean_short
wiki_state_hash: cb69085580deafae723c81dbad24ba970e6a97606cbed39283c8121f4304163a
---

# FTAI Aviation Ltd. (FTAI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -82.68 / 8.66 |
| Market Cap | $16.93B (Sweet Spot $2B-$80B: Yes) |
| Price | 165.59 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.022 / 1.024 |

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
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `CLEAN_SHORT` | **Signal Hubs:** [[HUB_SIGNAL_CLEAN_SHORT]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 62.89% | 3.29 | 0.1293 | 8.73% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $341.82 sits 94% above current price $175.71 for FTAI (11 analysts)
- **[medium] `mention_anomaly`:** FTAI experiencing significant mention volume spike: 24 mentions (2.1σ above its recent baseline)
- **[medium] `price_sentiment_divergence`:** FTAI price up 2.7% with significantly lower volume (449.07K vs 1.49M average, 0.3x), weak move that may not be sustainable
<!-- STAGE5_END -->
