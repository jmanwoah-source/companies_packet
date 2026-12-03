---
ticker: AEHR
name: "Aehr Test Systems"
pillar: SEMI_SUBSYSTEMS
tier: GOLDEN
net_score: 84.15
quant_composite_score: 92.08
market_cap: 1429852888.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 1.06
s5_sv_pct: 58.47
s5_dtc: 1.39
s5_pc_vol: 0.645
s5_em_5d_pct: 14.98
s5_div: 0.22
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/golden
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 552a71eee77523fb0cabf6cdb81fadbc7d7e067170ac78630c6b5c78d285fc67
---

# Aehr Test Systems (AEHR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 84.15 / 92.08 |
| Market Cap | $1.43B (Sweet Spot $2B-$80B: No) |
| Price | 43.60 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.062 / 0.020 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9990 / 1.7328 / 0.577 |
| Primary 0.45d Spread / OI / DTE | 35.09% / 0 / 50 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 34.48% / 0.0 |
| Risk Note |  | convexity_gate: spread 35.1%; OI 0 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ACLS]], [[ACMR]], [[COHU]], [[FORM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.06 | 58.47% | 1.39 | 0.6452 | 14.98% | 0.2196 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ACLS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $117.00 sat 117% above AEHR's price of $53.83 when this signal was computed (5 analysts)
- **[medium] `options_oi_wall_concentration`:** AEHR has a large put open-interest wall at the $7.50 strike for 2027-01-15: 13,131 contracts, 23% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `options_skew_extreme`:** AEHR 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.

### Active Narratives
- Sandisk Extends Slide as TrendForce Flags Softer NAND Prices, Leaving Shares About 74% Below June Peak *(sent=-0.9)*
- Aehr Test Systems Receives AI-Related Follow-on Order, EVP Sells Shares *(sent=0.4615384615384616)*
<!-- STAGE5_END -->
