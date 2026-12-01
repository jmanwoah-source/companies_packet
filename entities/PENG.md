---
ticker: PENG
name: "Penguin Solutions, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -23.78
quant_composite_score: 38.11
market_cap: 2370499090.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 8.03
s5_sv_pct: 49.3
s5_dtc: 2.36
s5_pc_vol: 1.108
s5_em_5d_pct: 12.65
s5_div: 0.564
s5_wc_mat: null
s5_updated: "2026-12-01"
tags:
- pillar/ai_infra
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
- signal/sympathy_lag
wiki_state_hash: 1456673f3eff7821e6399f7a2449d87876f9b899da8a00b19aa771293cf004a9
---

# Penguin Solutions, Inc. (PENG)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -23.78 / 38.11 |
| Market Cap | $2.37B (Sweet Spot $2B-$80B: Yes) |
| Price | 39.35 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.518 / 0.725 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9372 / 1.6717 / 0.561 |
| Primary 0.45d Spread / OI / DTE | 9.52% / 1100 / 45 |
| 25d Skew Norm / 5d Delta | 0.0530 / N/A |
| 25d Call Wing (Spread / OI) | 43.90% / 410.0 |
| 25d Put Wing (Spread / OI) | 16.22% / 860.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-05 (days: 35, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: XSD (2.18%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[SMCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.03 | 49.3% | 2.36 | 1.1084 | 12.65% | 0.5639 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SMCI]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $85.63 sits 104% above current price $41.94 for PENG (8 analysts)
- **[medium] `sentiment_price_divergence`:** PENG sentiment reads bearish (-0.25) while the share price rose 6.6% on Nov 30
- **[medium] `price_sentiment_divergence`:** PENG price up 6.3% with lower than average volume (1.20M vs 2.03M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
