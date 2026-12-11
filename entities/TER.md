---
ticker: TER
name: "Teradyne, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 49.1
quant_composite_score: 74.55
market_cap: 36783050000.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 16.66
s5_sv_pct: 56.34
s5_dtc: 2.23
s5_pc_vol: 0.359
s5_em_5d_pct: 11.68
s5_div: 0.231
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/robo
- etf/smh
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: a3bddf45da47c1d4e7f553ac355a0bbb83c403ed8e1d9a855a0216a1494e9728
---

# Teradyne, Inc. (TER)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 49.10 / 74.55 |
| Market Cap | $36.78B (Sweet Spot $2B-$80B: Yes) |
| Price | 235.60 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.679 / 0.223 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7696 / 0.9888 / 0.778 |
| Primary 0.45d Spread / OI / DTE | 14.21% / 242 / 35 |
| 25d Skew Norm / 5d Delta | 0.1755 / 0.1413 |
| 25d Call Wing (Spread / OI) | 66.67% / 218.0 |
| 25d Put Wing (Spread / OI) | 40.41% / 8282.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 47, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.24%), SMH (1.04%), QTUM (0.96%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 20% / +5.0 |
| 10-K Corpus / Degraded | 14999 chars / No |
| Primary Risk | No evidence of dilution, churn, margin compression, or guidance cuts. Inventory normalization cited as positive. No thesis-breaking red flags. |
| Tribunal Summary | Strong AI-driven growth (70% YoY) and >60% AI revenue mix support bullish thesis. Customer concentration is acknowledged but stable. Inventory build is balanced (50/50). No dilution or churn risks identified in transcript or 10-K. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[COHU]], [[FORM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 16.66 | 56.34% | 2.23 | 0.359 | 11.68% | 0.2307 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $394.00 was 86% above TER's recorded price of $211.44 (16 analysts)
- **[medium] `price_sentiment_divergence`:** TER price down 7.5% with significantly lower volume (0 vs 3.49M average, 0.0x), weak move that may not be sustainable
- **[high] `short_volume_ratio_spike`:** Short selling pressure on TER surged to 60% of volume, well above its 20-day avg of 14%

### Active Narratives
- Teradyne Beats Q3 Estimates on AI Test Demand as Stock Slides 6% *(sent=0.3888888888888889)*
- UBS lifts S&P 500 year‑end target to 8,100 while analysts tweak stock forecasts *(sent=0.27586206896551724)*
<!-- STAGE5_END -->
