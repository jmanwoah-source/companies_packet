---
ticker: SBAC
name: "SBA Communications Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -2.08
quant_composite_score: 48.96
market_cap: 18974567600.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 3.06
s5_sv_pct: 50.04
s5_dtc: 2.91
s5_pc_vol: 18.0
s5_em_5d_pct: 4.88
s5_div: 0.311
s5_wc_mat: 0.471
s5_updated: "2026-12-09"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 7c22bcead578b8a24e4c3841fd198dc59480c9a83056dfc212262ce91cc39246
---

# SBA Communications Corporation (SBAC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -2.08 / 48.96 |
| Market Cap | $18.97B (Sweet Spot $2B-$80B: Yes) |
| Price | 181.70 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.467 / 0.484 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3440 / 0.3533 / 0.974 |
| Primary 0.45d Spread / OI / DTE | 69.92% / 2 / 37 |
| 25d Skew Norm / 5d Delta | 0.0875 / N/A |
| 25d Call Wing (Spread / OI) | 132.20% / 7.0 |
| 25d Put Wing (Spread / OI) | 73.17% / 0.0 |
| Risk Note |  | convexity_gate: spread 69.9%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (4.92%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AMT]], [[CCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 3.06 | 50.04% | 2.91 | 18.0 | 4.88% | 0.3111 | 0.471 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AMT]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SBAC surged to 91% of volume, well above its 20-day avg of 16%
- **[high] `mentions_3std_deviation`:** SBAC Mentions is significantly above, 5.6 standard deviations above baseline (current: 14.00, baseline: 3.56)
- **[medium] `mention_anomaly`:** SBAC experiencing significant mention volume spike: 14 mentions (3.8σ above its recent baseline)

### SEC Item 1A Risk Diff (10-K 2026-02-27, mat=0.471)
- [MODIFIED] Recently, the U.S. wireless service provider market has reduced to three nationwide wireless service providers, AT&T Wireless, T-Mobile, and Verizon Wireless, and our dependence on these three wireles
- [MODIFIED] Tigo (1) 11.3% 5.8% 5.6% (1)The increase in site leasing revenue derived from Tigo was due to the sites purchased from Millicom during the year ended December 31, 2025.
<!-- STAGE5_END -->
