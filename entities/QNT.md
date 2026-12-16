---
ticker: QNT
name: "Quantinuum Inc. Class A Common Stock"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -23.84
quant_composite_score: 38.08
market_cap: 13328657490.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 10.44
s5_sv_pct: 51.54
s5_dtc: 1.82
s5_pc_vol: 0.594
s5_em_5d_pct: 14.57
s5_div: 0.03
s5_wc_mat: 0.256
s5_updated: "2026-12-16"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/sympathy_lag
wiki_state_hash: 45277e6bf307dd6b1f45aef34797e18ef65fe36b2058140216c72d84afe9cf64
---

# Quantinuum Inc. Class A Common Stock (QNT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -23.84 / 38.08 |
| Market Cap | $13.33B (Sweet Spot $2B-$80B: Yes) |
| Price | 50.62 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.530 / 0.737 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0268 / 1.2785 / 0.803 |
| Primary 0.45d Spread / OI / DTE | 16.87% / 816 / 30 |
| 25d Skew Norm / 5d Delta | -0.1144 / -0.1831 |
| 25d Call Wing (Spread / OI) | 82.35% / 503.0 |
| 25d Put Wing (Spread / OI) | 59.26% / 80.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.48%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[IONQ]], [[QBTS]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.44 | 51.54% | 1.82 | 0.594 | 14.57% | 0.0305 | 0.256 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[IONQ]], [[QBTS]], [[RGTI]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $72.31 was 32% above QNT's recorded price of $54.40 (13 analysts)
- **[medium] `sentisense_score_3std_deviation`:** QNT SentiSense Score is significantly above, 3.3 standard deviations above baseline (current: 44.93, baseline: 7.03)
- **[medium] `mention_anomaly`:** QNT experiencing significant mention volume spike: 26 mentions (2.2σ above its recent baseline)
<!-- STAGE5_END -->
