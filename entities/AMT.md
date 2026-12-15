---
ticker: AMT
name: "American Tower Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -23.95
quant_composite_score: 38.02
market_cap: 87744148800.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.2
s5_sv_pct: 49.38
s5_dtc: 2.4
s5_pc_vol: 0.88
s5_em_5d_pct: 3.65
s5_div: -0.075
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 1e3924daed36dc663fa080381c57a5a61a115655243ea243885426cbb6c9daab
---

# American Tower Corporation (AMT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -23.95 / 38.02 |
| Market Cap | $87.74B (Sweet Spot $2B-$80B: No) |
| Price | 189.20 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.423 / 0.630 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2495 / 0.2752 / 0.907 |
| Primary 0.45d Spread / OI / DTE | 17.28% / 869 / 31 |
| 25d Skew Norm / 5d Delta | 0.3295 / 0.1698 |
| 25d Call Wing (Spread / OI) | 78.26% / 1906.0 |
| 25d Put Wing (Spread / OI) | 40.00% / 214.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (16.26%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[CCI]], [[SBAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.2 | 49.38% | 2.4 | 0.88 | 3.65% | -0.0755 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** AMT sentiment reads bullish (0.43) while the share price fell 1.4% on Dec 10
- **[high] `short_volume_ratio_spike`:** Short selling pressure on AMT surged to 206% of volume, well above its 20-day avg of 15%
- **[medium] `sentiment_price_divergence`:** AMT sentiment reads bullish (0.71) while the share price fell 0.9% on Dec 9
<!-- STAGE5_END -->
