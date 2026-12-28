---
ticker: CCI
name: "Crown Castle Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -52.72
quant_composite_score: 23.64
market_cap: 39097466457.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 10.07
s5_sv_pct: 21.22
s5_dtc: 4.19
s5_pc_vol: 0.111
s5_em_5d_pct: 3.44
s5_div: 0.0
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 60fd01e8c83228e615a7bf12c6d2584ee32915e3f93125f2b953aa5b4124a58f
---

# Crown Castle Inc. (CCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -52.72 / 23.64 |
| Market Cap | $39.10B (Sweet Spot $2B-$80B: Yes) |
| Price | 91.89 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.179 / 0.677 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2988 / 0.2160 / 1.383 |
| Primary 0.45d Spread / OI / DTE | 15.79% / 364 / 53 |
| 25d Skew Norm / 5d Delta | 0.0301 / 0.0631 |
| 25d Call Wing (Spread / OI) | 40.00% / 410.0 |
| 25d Put Wing (Spread / OI) | 31.58% / 105.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 37, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (11.65%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[AMT]], [[SBAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.07 | 21.22% | 4.19 | 0.1114 | 3.44% | 0.0 | 0.0 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** CCI shows unusual volume drop: 1.04M vs 3.01M average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `options_oi_wall_concentration`:** CCI has a large call open-interest wall at the $85 strike for 2027-01-15: 15,539 contracts, 34% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `price_sentiment_divergence`:** CCI price up 2.2% with significantly lower volume (0 vs 2.89M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
