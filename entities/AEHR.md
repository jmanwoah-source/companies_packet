---
ticker: AEHR
name: "Aehr Test Systems"
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 73.97
quant_composite_score: 86.98
market_cap: 1429852888.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 42.83
s5_dtc: 1.39
s5_pc_vol: 1.099
s5_em_5d_pct: 16.97
s5_div: 0.085
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/emerging_edge
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: def4f7059766c174b23af87f27a7cf04edaf4049e0658a9aa844818ffee356d6
---

# Aehr Test Systems (AEHR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 73.97 / 86.98 |
| Market Cap | $1.43B (Sweet Spot $2B-$80B: No) |
| Price | 43.60 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.875 / 0.068 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0931 / 1.8847 / 0.580 |
| Primary 0.45d Spread / OI / DTE | 18.95% / 345 / 48 |
| 25d Skew Norm / 5d Delta | 0.1825 / N/A |
| 25d Call Wing (Spread / OI) | 18.56% / 417.0 |
| 25d Put Wing (Spread / OI) | 22.22% / 777.0 |
| Risk Note |  | convexity_gate: spread 18.9% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 65% / -8.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Customer Concentration | 93.0% |
| Primary Risk | Extreme customer concentration (93% FY24) and reliance on small number of high-value transactions with significant cancellation risk creates high bull trap potential. |
| Tribunal Summary | While AltmanZ is fortress-level (24.31), the business model is structurally fragile. Revenue is highly concentrated among a few customers (93% in FY24) and subject to cancellation. This creates a binary risk profile where losing one major client could devastate the thesis, making the LONG CALL setup risky despite strong balance sheet metrics. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ACLS]], [[ACMR]], [[COHU]], [[FORM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 42.83% | 1.39 | 1.0993 | 16.97% | 0.0848 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $117.00 sits 168% above current price $43.60 for AEHR (5 analysts)
- **[medium] `price_sentiment_divergence`:** AEHR price up 5.2% with lower than average volume (1.26M vs 2.44M average, 0.5x), weak move that may not be sustainable
- **[medium] `options_skew_extreme`:** AEHR 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
