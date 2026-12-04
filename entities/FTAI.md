---
ticker: FTAI
name: "FTAI Aviation Ltd."
pillar: DEFENSE
tier: MIRAGE_SHORT
net_score: -84.61
quant_composite_score: 7.7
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
s5_d30: -12.75
s5_sv_pct: 64.34
s5_dtc: 3.29
s5_pc_vol: 2.073
s5_em_5d_pct: 8.45
s5_div: -0.108
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/note_low_liq
- action/clean_short
wiki_state_hash: 3b0e82bcd9ecf4243ec070748d9e153e25f764757f627a027695989476608d23
---

# FTAI Aviation Ltd. (FTAI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -84.61 / 7.70 |
| Market Cap | $16.93B (Sweet Spot $2B-$80B: Yes) |
| Price | 165.59 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.035 / 1.090 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6276 / 0.9489 / 0.661 |
| Primary 0.45d Spread / OI / DTE | 67.21% / 3 / 49 |
| 25d Skew Norm / 5d Delta | 0.0833 / 0.0388 |
| 25d Call Wing (Spread / OI) | 171.43% / 0.0 |
| 25d Put Wing (Spread / OI) | 99.37% / 0.0 |
| Risk Note |  | convexity_gate: spread 67.2%; OI 3 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `CLEAN_SHORT` | **Signal Hubs:** [[HUB_SIGNAL_CLEAN_SHORT]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -12.75 | 64.34% | 3.29 | 2.073 | 8.45% | -0.1077 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $332.92 was 80% above FTAI's $184.50 price on Dec 4 (12 analysts)
- **[medium] `mention_anomaly`:** FTAI experiencing significant mention volume spike: 24 mentions (2.1σ above its recent baseline)
- **[medium] `price_sentiment_divergence`:** FTAI price up 2.7% with significantly lower volume (449.07K vs 1.49M average, 0.3x), weak move that may not be sustainable
<!-- STAGE5_END -->
