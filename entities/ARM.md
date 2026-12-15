---
ticker: ARM
name: "Arm Holdings plc American Depositary Shares"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 36.74
quant_composite_score: 68.37
market_cap: 167936500000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 25.43
s5_sv_pct: 40.76
s5_dtc: 3.29
s5_pc_vol: 1.185
s5_em_5d_pct: 11.2
s5_div: 0.071
s5_wc_mat: null
s5_updated: "2026-12-15"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: e883b335caca9ac52fd64e51f339367854648daf59db3f39e0ff0581320d6d12
---

# Arm Holdings plc American Depositary Shares (ARM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 36.74 / 68.37 |
| Market Cap | $167.94B (Sweet Spot $2B-$80B: No) |
| Price | 156.95 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.646 / 0.318 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8432 / 1.0956 / 0.770 |
| Primary 0.45d Spread / OI / DTE | 17.19% / 2771 / 31 |
| 25d Skew Norm / 5d Delta | 0.0359 / -0.0606 |
| 25d Call Wing (Spread / OI) | 10.36% / 2520.0 |
| 25d Put Wing (Spread / OI) | 19.35% / 7337.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (0.87%), QTUM (0.70%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 25.43 | 40.76% | 3.29 | 1.1851 | 11.2% | 0.0713 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $267.73 was 76% above ARM's recorded price of $151.90 (40 analysts)
- **[medium] `options_skew_extreme`:** ARM 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** ARM price down 3.2% with lower than average volume (4.00M vs 5.48M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
