---
ticker: AMAT
name: "Applied Materials, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 30.24
quant_composite_score: 65.12
market_cap: 255220937669.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -35.17
s5_sv_pct: 39.55
s5_dtc: 2.55
s5_pc_vol: 1.185
s5_em_5d_pct: 9.42
s5_div: -0.145
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
wiki_state_hash: cc8ef6d033055cfdcd2a1ddd37df32d183b323db709cbe36e422b934a2d52c66
---

# Applied Materials, Inc. (AMAT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 30.24 / 65.12 |
| Market Cap | $255.22B (Sweet Spot $2B-$80B: No) |
| Price | 321.60 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.554 / 0.289 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7066 / 0.8963 / 0.788 |
| Primary 0.45d Spread / OI / DTE | 4.99% / 700 / 36 |
| 25d Skew Norm / 5d Delta | 0.1139 / 0.0277 |
| 25d Call Wing (Spread / OI) | 6.84% / 555.0 |
| 25d Put Wing (Spread / OI) | 10.63% / 705.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: SMH (4.06%), QTUM (0.91%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 15500 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 9.97), strong AI-driven backlog growth, no customer concentration or inventory stall risks identified in transcript. |
| Tribunal Summary | Thin short wing and low liquidity (IV 63%) pose execution risk, but fundamentals are pristine. Bearish sentiment anomaly (-5.7% move) contradicts strong guidance. No bull traps found. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ACLS]], [[KLAC]], [[LRCX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -35.17 | 39.55% | 2.55 | 1.1849 | 9.42% | -0.1453 | 0.0 |

### PRO Anomalies
- **[high] `trending_stock_bearish`:** AMAT is trending bearish with a -6.8% price move and negative sentiment shift
- **[medium] `analyst_target_divergence`:** Analyst mean target $557.14 was 70% above AMAT's recorded price of $325.98 (35 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on AMAT surged to 77% of volume, well above its 20-day avg of 10%

### Active Narratives
- Nvidia Investors Urge a Deliberate CEO Search as Petition to Reinstate Huang Grows Ahead of Earnings *(sent=-0.3523809523809524)*
- Applied Materials Beats Q4 Estimates on 53% Revenue Growth, Guides Q1 Above $11 Billion on AI Demand *(sent=0.3928571428571429)*
<!-- STAGE5_END -->
