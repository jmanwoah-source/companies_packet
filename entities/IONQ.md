---
ticker: IONQ
name: "IonQ, Inc."
pillar: NEXTGEN_COMPUTE
tier: MIRAGE_SHORT
net_score: -80.43
quant_composite_score: 9.78
market_cap: 10798601110.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "CLEAN_SHORT"
s5_d30: -8.86
s5_sv_pct: 53.86
s5_dtc: 2.15
s5_pc_vol: 0.318
s5_em_5d_pct: 13.88
s5_div: -0.312
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/note_low_liq
- action/clean_short
- signal/sympathy_lag
wiki_state_hash: fcd05b053bf6d946ad25737a0161ee49a46d7d8694646466a64ea822cbfb87e0
---

# IonQ, Inc. (IONQ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -80.43 / 9.78 |
| Market Cap | $10.80B (Sweet Spot $2B-$80B: Yes) |
| Price | 24.97 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.074 / 1.018 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.1847 / 1.4588 / 0.812 |
| Primary 0.45d Spread / OI / DTE | 76.24% / 14 / 49 |
| 25d Skew Norm / 5d Delta | 0.2674 / N/A |
| 25d Call Wing (Spread / OI) | 66.67% / 0.0 |
| 25d Put Wing (Spread / OI) | 106.86% / 3.0 |
| Risk Note |  | convexity_gate: spread 76.2%; OI 14 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.03%), QTUM (0.63%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-30 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 8981 chars / No |
| Primary Risk | High AltmanZ (3.54) and explosive revenue growth (336% YoY) create severe bear-trap risk. Fortress balance sheet supports continued burn for growth, contradicting distress thesis. |
| Tribunal Summary | PUT thesis relies on distress, but IONQ shows fortress liquidity (Z=3.54) and hyper-growth (336% rev growth). High cash burn is strategic for scale, not distress. Risk of squeeze on momentum. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `CLEAN_SHORT` | **Signal Hubs:** [[HUB_SIGNAL_CLEAN_SHORT]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INFQ]], [[QBTS]], [[QNT]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.86 | 53.86% | 2.15 | 0.3178 | 13.88% | -0.3116 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[INFQ]], [[QBTS]], [[QUBT]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $54.28 was 56% above IONQ's $34.64 price on Dec 4 (14 analysts)
- **[medium] `mentions_3std_deviation`:** IONQ Mentions is significantly above, 3.9 standard deviations above baseline (current: 90.00, baseline: 27.38)
- **[medium] `mention_anomaly`:** IONQ experiencing significant mention volume spike: 90 mentions (3.1σ above its recent baseline)

### Active Narratives
- IonQ Reports 336% Revenue Growth and Raises Full-Year Guidance *(sent=0.2916666666666667)*
- IonQ shares plunge 9% after $2 billion capital raise priced at $40 per share *(sent=-0.07142857142857142)*
<!-- STAGE5_END -->
