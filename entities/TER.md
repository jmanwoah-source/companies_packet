---
ticker: TER
name: "Teradyne, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 78.63
quant_composite_score: 89.32
market_cap: 38325565000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 13.95
s5_sv_pct: 48.95
s5_dtc: 2.23
s5_pc_vol: 0.305
s5_em_5d_pct: 8.39
s5_div: 0.112
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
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
wiki_state_hash: 8d352ee3aec03651a148deeeb5994147276ff8ef31251becc89b48e635f0606b
---

# Teradyne, Inc. (TER)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 78.63 / 89.32 |
| Market Cap | $38.33B (Sweet Spot $2B-$80B: Yes) |
| Price | 245.48 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.923 / 0.021 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7078 / 0.8646 / 0.819 |
| Primary 0.45d Spread / OI / DTE | 21.20% / 12 / 57 |
| 25d Skew Norm / 5d Delta | 0.0603 / 0.0063 |
| 25d Call Wing (Spread / OI) | 42.94% / 7.0 |
| 25d Put Wing (Spread / OI) | 16.28% / 303.0 |
| Risk Note |  | convexity_gate: spread 21.2%; OI 12 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 34, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: ROBO (1.26%), SMH (1.04%), QTUM (0.98%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 20% / +5.0 |
| 10-K Corpus / Degraded | 14999 chars / No |
| Primary Risk | No evidence of dilution, churn, margin compression, or guidance cuts. Inventory normalization cited as positive. No thesis-breaking red flags. |
| Tribunal Summary | Strong AI-driven growth (70% YoY) and >60% AI revenue mix support bullish thesis. Customer concentration is acknowledged but stable. Inventory build is balanced (50/50). No dilution or churn risks identified in transcript or 10-K. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[COHU]], [[FORM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 13.95 | 48.95% | 2.23 | 0.305 | 8.39% | 0.1116 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $376.81 was 66% above TER's recorded price of $226.39 (16 analysts)
- **[medium] `price_sentiment_divergence`:** TER price down 8.3% with significantly lower volume (0 vs 3.37M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** TER price up 7.4% with significantly lower volume (0 vs 3.15M average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Teradyne Beats Q3 Estimates on AI Test Demand as Stock Slides 6% *(sent=0.3888888888888889)*
- UBS lifts S&P 500 year‑end target to 8,100 while analysts tweak stock forecasts *(sent=0.27586206896551724)*
<!-- STAGE5_END -->
