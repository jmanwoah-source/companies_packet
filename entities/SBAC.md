---
ticker: SBAC
name: "SBA Communications Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 24.74
quant_composite_score: 62.37
market_cap: 18828368400.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 60.8
s5_dtc: 3.46
s5_pc_vol: 11.0
s5_em_5d_pct: 4.61
s5_div: 0.333
s5_wc_mat: 0.471
s5_updated: "2026-12-11"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 6ef526df387bbfbf9573fbb86766f0d5b68b5fdb671a692c63836091e5f7fb69
---

# SBA Communications Corporation (SBAC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 24.74 / 62.37 |
| Market Cap | $18.83B (Sweet Spot $2B-$80B: Yes) |
| Price | 180.30 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.678 / 0.464 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3304 / 0.3857 / 0.857 |
| Primary 0.45d Spread / OI / DTE | 76.64% / 11 / 35 |
| 25d Skew Norm / 5d Delta | -0.0218 / N/A |
| 25d Call Wing (Spread / OI) | 161.54% / 38.0 |
| 25d Put Wing (Spread / OI) | 135.48% / 13.0 |
| Risk Note |  | convexity_gate: spread 76.6%; OI 11 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (5.26%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[AMT]], [[CCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 60.8% | 3.46 | 11.0 | 4.61% | 0.3325 | 0.471 |

### PRO Anomalies
- **[high] `mentions_3std_deviation`:** SBAC Mentions is significantly above, 4.1 standard deviations above baseline (current: 17.00, baseline: 4.00)
- **[medium] `mention_anomaly`:** SBAC experiencing significant mention volume spike: 17 mentions (3.2σ above its recent baseline)
- **[medium] `options_pc_ratio_extreme`:** SBAC put/call volume ratio reached the 96th percentile of its 1-year range (11.00): put activity is unusually heavy relative to this stock's own history.

### SEC Item 1A Risk Diff (10-K 2026-02-27, mat=0.471)
- [MODIFIED] Recently, the U.S. wireless service provider market has reduced to three nationwide wireless service providers, AT&T Wireless, T-Mobile, and Verizon Wireless, and our dependence on these three wireles
- [MODIFIED] Tigo (1) 11.3% 5.8% 5.6% (1)The increase in site leasing revenue derived from Tigo was due to the sites purchased from Millicom during the year ended December 31, 2025.
<!-- STAGE5_END -->
