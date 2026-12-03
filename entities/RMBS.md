---
ticker: RMBS
name: "Rambus Inc."
pillar: SEMI_SUBSYSTEMS
tier: GOLDEN
net_score: 78.52
quant_composite_score: 89.26
market_cap: 7861917360.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 56.13
s5_dtc: 2.52
s5_pc_vol: 0.589
s5_em_5d_pct: 10.45
s5_div: 0.372
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/golden
- gate/note_convexity
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: ea402ecbc2349c01ca2ad87a6ef0a0aadf1171452101010f186fb16a9caf078f
---

# Rambus Inc. (RMBS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 78.52 / 89.26 |
| Market Cap | $7.86B (Sweet Spot $2B-$80B: Yes) |
| Price | 73.41 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.900 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 60, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.58%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 7845 chars / No |
| Primary Risk | Clean bull case: Record Q3 results, strong balance sheet (AltmanZ 35.73), no dilution/churn risks. Thin short wing is minor liquidity risk. |
| Tribunal Summary | Thesis holds. Record Q3 execution, fortress balance sheet, and AI tailwinds support CALL. Thin short wing limits upside liquidity but fundamental momentum is strong. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ALAB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 56.13% | 2.52 | 0.5894 | 10.45% | 0.3724 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ALAB]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $140.57 sat 79% above RMBS's price of $78.31 when this signal was computed (7 analysts)
- **[medium] `options_pc_ratio_extreme`:** RMBS put/call volume ratio reached the 96th percentile of its 1-year range (2.03): put activity is unusually heavy relative to this stock's own history.
- **[medium] `options_skew_extreme`:** RMBS 25-delta skew steepened to the 95th percentile of its 1-year range: demand for downside protection is unusually strong.

### Active Narratives
- Tesla and Lumentum Shares Surge Amid Analyst Upgrades and Buy Ratings *(sent=0.5454545454545454)*
<!-- STAGE5_END -->
