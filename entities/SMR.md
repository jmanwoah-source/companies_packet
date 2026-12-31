---
ticker: SMR
name: "NuScale Power Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -1.05
quant_composite_score: 49.47
market_cap: 903479152.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 6.55
s5_sv_pct: 57.47
s5_dtc: 2.96
s5_pc_vol: 0.198
s5_em_5d_pct: 12.92
s5_div: 0.356
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/energy_materials
- etf/ura
- mcap/small
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 27a0dfadaeb249fdc828ad8c2602ca6250c8f1a1b2df77970d94a5f5d4f79c8c
---

# NuScale Power Corporation (SMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -1.05 / 49.47 |
| Market Cap | $903.5M (Sweet Spot $2B-$80B: No) |
| Price | 3.03 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.486 / 0.495 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.0708 / 0.9453 / 1.133 |
| Primary 0.45d Spread / OI / DTE | 12.35% / 2608 / 50 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 32.26% / 6277.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-25 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: URA (1.40%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[OKLO]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.55 | 57.47% | 2.96 | 0.1976 | 12.92% | 0.356 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[OKLO]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $7.32 was 156% above SMR's recorded price of $2.85 (17 analysts)
- **[medium] `options_skew_extreme`:** SMR 25-delta skew flattened to the 3rd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `price_sentiment_divergence`:** SMR price down 5.0% with lower than average volume (24.58M vs 32.92M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
