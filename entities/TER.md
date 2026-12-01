---
ticker: TER
name: "Teradyne, Inc."
pillar: SEMI_SUBSYSTEMS
tier: GOLDEN
net_score: 82.82
quant_composite_score: 91.41
market_cap: 34809630000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 6.49
s5_sv_pct: 56.09
s5_dtc: 1.63
s5_pc_vol: 0.6
s5_em_5d_pct: 11.0
s5_div: -0.118
s5_wc_mat: 0.0
s5_updated: "2026-12-01"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/robo
- etf/smh
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/golden
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 45c5c3736220504c1da7fc9cb9bff4621dfd1dc5888339fb185794144ea4d48a
---

# Teradyne, Inc. (TER)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 82.82 / 91.41 |
| Market Cap | $34.81B (Sweet Spot $2B-$80B: Yes) |
| Price | 222.96 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.045 / 0.040 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7480 / 1.1964 / 0.625 |
| Primary 0.45d Spread / OI / DTE | 32.04% / 214 / 45 |
| 25d Skew Norm / 5d Delta | 0.1210 / N/A |
| 25d Call Wing (Spread / OI) | 48.45% / 296.0 |
| 25d Put Wing (Spread / OI) | 32.43% / 354.0 |
| Risk Note |  | convexity_gate: spread 32.0% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.13%), SMH (0.96%), QTUM (0.92%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-01 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 14794 chars / No |
| Primary Risk | No bull traps. Fortress balance sheet, strong AI tailwinds, inventory normalization, no dilution or churn risks. |
| Tribunal Summary | Strong CALL setup. Fortress balance sheet (AltmanZ 14.85), AI-driven revenue >60%, HBM stack height reversal increases test intensity. Inventory normalizing, not stalling. No dilution or customer concentration risks cited. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[COHU]], [[FORM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.49 | 56.09% | 1.63 | 0.5998 | 11.0% | -0.1185 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $394.00 sits 66% above current price $236.60 for TER (16 analysts)
- **[medium] `options_skew_extreme`:** TER 25-delta skew steepened to the 99th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** TER price up 5.1% with lower than average volume (2.64M vs 3.63M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
