---
ticker: TER
name: "Teradyne, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 69.91
quant_composite_score: 84.96
market_cap: 35248341250.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 28.18
s5_sv_pct: 48.49
s5_dtc: 2.23
s5_pc_vol: 0.197
s5_em_5d_pct: 11.0
s5_div: 0.029
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/robo
- etf/smh
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 3cf0359d6671e4e87db550f7e3b06124d3521de5a3bcf946fb0cc93ef02d473b
---

# Teradyne, Inc. (TER)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 69.91 / 84.96 |
| Market Cap | $35.25B (Sweet Spot $2B-$80B: Yes) |
| Price | 225.77 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.778 / 0.042 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8400 / 1.0250 / 0.820 |
| Primary 0.45d Spread / OI / DTE | 24.58% / 257 / 32 |
| 25d Skew Norm / 5d Delta | 0.0511 / -0.1074 |
| 25d Call Wing (Spread / OI) | 23.73% / 219.0 |
| 25d Put Wing (Spread / OI) | 53.61% / 8281.0 |
| Risk Note |  | convexity_gate: spread 24.6% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 44, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.09%), SMH (0.97%), QTUM (0.86%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 20% / +5.0 |
| 10-K Corpus / Degraded | 14999 chars / No |
| Primary Risk | No evidence of dilution, churn, margin compression, or guidance cuts. Inventory normalization cited as positive. No thesis-breaking red flags. |
| Tribunal Summary | Strong AI-driven growth (70% YoY) and >60% AI revenue mix support bullish thesis. Customer concentration is acknowledged but stable. Inventory build is balanced (50/50). No dilution or churn risks identified in transcript or 10-K. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[COHU]], [[FORM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 28.18 | 48.49% | 2.23 | 0.1974 | 11.0% | 0.0293 | 0.0 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** TER 25-delta skew steepened to the 99th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `options_pc_ratio_extreme`:** TER put/call volume ratio fell to the 4th percentile of its 1-year range (0.20): call activity is unusually dominant relative to this stock's own history.
- **[medium] `analyst_target_divergence`:** Analyst mean target $394.00 was 74% above TER's recorded price of $225.77 (16 analysts)

### Active Narratives
- Teradyne Beats Q3 Estimates on AI Test Demand as Stock Slides 6% *(sent=0.3888888888888889)*
- UBS lifts S&P 500 year‑end target to 8,100 while analysts tweak stock forecasts *(sent=0.27586206896551724)*
<!-- STAGE5_END -->
