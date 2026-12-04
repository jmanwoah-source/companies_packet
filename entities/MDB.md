---
ticker: MDB
name: "MongoDB, Inc."
pillar: NEXTGEN_COMPUTE
tier: GOLDEN
net_score: 91.84
quant_composite_score: 95.92
market_cap: 25747868471.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -15.48
s5_sv_pct: 34.86
s5_dtc: 2.29
s5_pc_vol: 0.673
s5_em_5d_pct: 8.39
s5_div: 0.089
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/golden
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 1497b173db5512abc6887ace43e4790b549e3c4cce77f423db2a0f908075289e
---

# MongoDB, Inc. (MDB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 91.84 / 95.92 |
| Market Cap | $25.75B (Sweet Spot $2B-$80B: Yes) |
| Price | 320.12 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.431 / 0.089 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5583 / 0.9923 / 0.563 |
| Primary 0.45d Spread / OI / DTE | 23.92% / 0 / 49 |
| 25d Skew Norm / 5d Delta | 0.1309 / -0.0167 |
| 25d Call Wing (Spread / OI) | 70.92% / 1.0 |
| 25d Put Wing (Spread / OI) | 51.55% / 3.0 |
| Risk Note |  | convexity_gate: spread 23.9%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: -3, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: QTUM (1.36%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-02 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 9982 chars / No |
| Primary Risk | Strong fundamentals (AltmanZ 20.27, +30.8% OpInc). No dilution, churn, or inventory stall. Clean CALL setup with accelerating growth and fortress balance sheet. |
| Tribunal Summary | Risk: AI adoption uncertainty and potential guidance misses. However, current momentum (Atlas +28.7%) and strong balance sheet (AltmanZ 20.27) outweigh binary risks for 30-60 DTE horizon. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ESTC]], [[SNOW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -15.48 | 34.86% | 2.29 | 0.6728 | 8.39% | 0.0893 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ESTC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $417.86 was 60% above MDB's $260.02 price on Dec 4 (36 analysts)
- **[high] `mentions_3std_deviation`:** MDB Mentions is significantly above, 6.5 standard deviations above baseline (current: 169.00, baseline: 19.41)
- **[high] `mention_anomaly`:** MDB experiencing extreme mention volume spike: 169 mentions (4.1σ above its recent baseline)

### Active Narratives
- MongoDB Beats Q3 Estimates, Raises FY27 Guidance as Atlas Growth Slows *(sent=-0.02631578947368421)*
- Salesforce Heads Into Dec. 2 Earnings With Options Pricing a Move of About 11% as Analysts Trim Targets *(sent=0.06451612903225806)*
<!-- STAGE5_END -->
