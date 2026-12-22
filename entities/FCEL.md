---
ticker: FCEL
name: "FuelCell Energy, Inc."
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -80.21
quant_composite_score: 9.9
market_cap: 560079171.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -39.03
s5_sv_pct: 64.83
s5_dtc: 4.71
s5_pc_vol: 0.41
s5_em_5d_pct: 15.81
s5_div: 0.013
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/energy_materials
- mcap/small
- tier/watchlist
- gate/note_low_liq
wiki_state_hash: 912bd5c2ca38fd8ec823c5351ad8f73bba46be6fd585787841ad510e0309e652
---

# FuelCell Energy, Inc. (FCEL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -80.21 / 9.90 |
| Market Cap | $560.1M (Sweet Spot $2B-$80B: No) |
| Price | 7.00 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.178 / 1.117 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9661 / 1.3414 / 0.720 |
| Primary 0.45d Spread / OI / DTE | 62.07% / 13 / 59 |
| 25d Skew Norm / 5d Delta | 0.0166 / 0.0221 |
| 25d Call Wing (Spread / OI) | 138.46% / 362.0 |
| 25d Put Wing (Spread / OI) | 100.00% / 0.0 |
| Risk Note |  | convexity_gate: spread 62.1%; OI 13 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-17 (days: -5, tag: CLEAN_WINDOW)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-19 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 34% / -2.0 |
| 10-K Corpus / Degraded | 14053 chars / No |
| Primary Risk | No fortress balance sheet (Z=-0.92). Management spin on AI demand contradicts 10-K risk factor rewrite and consistent post-earnings price drops. No short-squeeze floor evidence. |
| Tribunal Summary | PUT thesis supported by severe distress (Z=-0.92, F=2) and weak fundamentals. Bear trap risk is MODERATE due to potential oversold bounce, but no fortress cash or turnaround inflection exists. 10-K risk rewrite and 4 consecutive post-earnings drops confirm fragility. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[BE]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -39.03 | 64.83% | 4.71 | 0.4102 | 15.81% | 0.0133 | 0.0 |

### PRO Anomalies
- **[high] `sec_filing_risk_change`:** FCEL heavily rewrote the Risk Factors section in its new 10-K (filed 2026-12-17) vs the prior 10-K; change score 0.69 on a 0 to 1 scale
- **[medium] `stock_earnings_reaction_pattern`:** FCEL has closed lower after each of its last 4 earnings reports. Across its last 9 measured reports it fell after 5.
- **[medium] `analyst_target_divergence`:** Analyst mean target $19.30 was 157% above FCEL's recorded price of $7.50 (10 analysts)
<!-- STAGE5_END -->
