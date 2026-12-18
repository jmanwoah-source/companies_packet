---
ticker: FCEL
name: "FuelCell Energy, Inc."
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -87.13
quant_composite_score: 6.43
market_cap: 638834026.0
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
wiki_state_hash: 64116c274f6506c0332d419a636eca3b5dcc93d52ac4a60fea9591808e6dbbc2
---

# FuelCell Energy, Inc. (FCEL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -87.13 / 6.43 |
| Market Cap | $638.8M (Sweet Spot $2B-$80B: No) |
| Price | 7.99 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.078 / 1.216 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9658 / 1.3957 / 0.692 |
| Primary 0.45d Spread / OI / DTE | 48.28% / 26 / 42 |
| 25d Skew Norm / 5d Delta | -0.0611 / N/A |
| 25d Call Wing (Spread / OI) | 100.00% / 1.0 |
| 25d Put Wing (Spread / OI) | 58.82% / 3.0 |
| Risk Note |  | convexity_gate: spread 48.3%; OI 26 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-17 (days: -1, tag: CLEAN_WINDOW)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-18 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 14053 chars / No |
| Primary Risk | No fortress balance sheet (Z=-0.58); no cash/FCF cushion; no backlog inflection; management spin contradicted by 10-K risk rewrite and consistent post-earnings sell-offs. |
| Tribunal Summary | PUT thesis confirmed by severe distress (Z=-0.58, F=3). No bear trap risks: no fortress cash, no backlog surge, no guidance raise. 10-K risk rewrite and 4 consecutive post-earnings drops confirm fragility. High IV supports premium decay. |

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
