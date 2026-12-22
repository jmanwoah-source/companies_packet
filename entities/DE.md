---
ticker: DE
name: "Deere & Company"
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: -61.93
quant_composite_score: 19.04
market_cap: 167903832815.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "OK"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 9.86
s5_sv_pct: 36.08
s5_dtc: 3.42
s5_pc_vol: 0.822
s5_em_5d_pct: 4.33
s5_div: 0.137
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 54541f397cd5482e1fa49359d54312fa40be7e1828d990e586b3f4fe2b56376e
---

# Deere & Company (DE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -61.93 / 19.04 |
| Market Cap | $167.90B (Sweet Spot $2B-$80B: No) |
| Price | 622.73 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / OK |
| Bull / Bear Edge | 0.308 / 0.923 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3240 / 0.3630 / 0.892 |
| Primary 0.45d Spread / OI / DTE | 23.69% / 3 / 59 |
| 25d Skew Norm / 5d Delta | 0.0877 / -0.0509 |
| 25d Call Wing (Spread / OI) | 7.84% / 157.0 |
| 25d Put Wing (Spread / OI) | 12.18% / 185.0 |
| Risk Note |  | convexity_gate: spread 23.7%; OI 3 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-18 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.31%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.86 | 36.08% | 3.42 | 0.8223 | 4.33% | 0.1368 | 0.0 |

### PRO Anomalies
- **[high] `sec_filing_risk_change`:** DE heavily rewrote the Risk Factors section in its new 10-K (filed 2026-12-17) vs the prior 10-K; change score 0.71 on a 0 to 1 scale
- **[medium] `price_sentiment_divergence`:** DE price down 2.2% with significantly lower volume (0 vs 1.23M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** DE sentiment reads bullish (0.25) while the share price fell 4.4% on Dec 10
<!-- STAGE5_END -->
