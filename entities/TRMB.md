---
ticker: TRMB
name: "Trimble Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -56.38
quant_composite_score: 21.81
market_cap: 12927012826.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -19.88
s5_sv_pct: 54.12
s5_dtc: 3.3
s5_pc_vol: 0.006
s5_em_5d_pct: 4.4
s5_div: 0.013
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/ai_infra
- etf/grid
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 1438c22ba1cfd5361c23335a3350de0fc65094a2640fb901a81b3f898a82655b
---

# Trimble Inc. (TRMB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -56.38 / 21.81 |
| Market Cap | $12.93B (Sweet Spot $2B-$80B: Yes) |
| Price | 56.39 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.254 / 0.796 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3489 / 0.3296 / 1.058 |
| Primary 0.45d Spread / OI / DTE | 9.52% / 987 / 57 |
| 25d Skew Norm / 5d Delta | -0.0054 / N/A |
| 25d Call Wing (Spread / OI) | 25.00% / 21.0 |
| 25d Put Wing (Spread / OI) | 32.84% / 163.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 47, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.33%), GRID (0.06%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ADSK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -19.88 | 54.12% | 3.3 | 0.0058 | 4.4% | 0.0125 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $74.64 was 32% above TRMB's recorded price of $56.42 (11 analysts)
- **[medium] `options_skew_extreme`:** TRMB 25-delta skew flattened to the 1st percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `options_pc_ratio_extreme`:** TRMB put/call volume ratio fell to the 2nd percentile of its 1-year range (0.01): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
