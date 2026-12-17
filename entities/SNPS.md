---
ticker: SNPS
name: "Synopsys, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -29.84
quant_composite_score: 35.08
market_cap: 83362095000.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 11.73
s5_sv_pct: 46.85
s5_dtc: 3.43
s5_pc_vol: 1.286
s5_em_5d_pct: 6.53
s5_div: -0.134
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 8fbedb0241406745630dc531f8a5acbea6830ed7bcfde207d8d57af43b3de107
---

# Synopsys, Inc. (SNPS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -29.84 / 35.08 |
| Market Cap | $83.36B (Sweet Spot $2B-$80B: No) |
| Price | 435.00 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.476 / 0.738 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4312 / 0.6519 / 0.661 |
| Primary 0.45d Spread / OI / DTE | 29.35% / 14 / 43 |
| 25d Skew Norm / 5d Delta | 0.1250 / 0.1100 |
| 25d Call Wing (Spread / OI) | 63.21% / 0.0 |
| 25d Put Wing (Spread / OI) | 53.99% / 1.0 |
| Risk Note |  | convexity_gate: spread 29.3%; OI 14 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-08 (days: -9, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: SMH (2.66%), QTUM (1.36%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CDNS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 11.73 | 46.85% | 3.43 | 1.2855 | 6.53% | -0.1344 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[CDNS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $595.07 was 31% above SNPS's recorded price of $451.12 (25 analysts)
- **[medium] `sentiment_price_divergence`:** SNPS sentiment reads bullish (0.80) while the share price fell 1.4% on Dec 15
- **[medium] `sentiment_price_divergence`:** SNPS sentiment reads bullish (0.77) while the share price fell 1.4% on Dec 15
<!-- STAGE5_END -->
