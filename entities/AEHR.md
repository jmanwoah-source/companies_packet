---
ticker: AEHR
name: "Aehr Test Systems"
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 69.88
quant_composite_score: 84.94
market_cap: 1429852888.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -30.55
s5_sv_pct: 54.23
s5_dtc: 1.39
s5_pc_vol: 0.475
s5_em_5d_pct: 15.19
s5_div: 0.213
s5_wc_mat: null
s5_updated: "2026-12-02"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/emerging_edge
- gate/note_convexity
- signal/skew_extreme
wiki_state_hash: 6c6fc4d11f958e62a2d17df9fe645e13f634dd487d00f00599ef86ce41294e0f
---

# Aehr Test Systems (AEHR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 69.88 / 84.94 |
| Market Cap | $1.43B (Sweet Spot $2B-$80B: No) |
| Price | 43.60 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.752 / 0.017 |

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
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ACLS]], [[ACMR]], [[COHU]], [[FORM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -30.55 | 54.23% | 1.39 | 0.4755 | 15.19% | 0.2127 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $117.00 sits 116% above current price $54.02 for AEHR (5 analysts)
- **[medium] `options_oi_wall_concentration`:** AEHR has a large put open-interest wall at the $7.50 strike for 2027-01-15: 13,131 contracts, 24% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `options_skew_extreme`:** AEHR 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.

### Active Narratives
- Sandisk Extends Slide as TrendForce Flags Softer NAND Prices, Leaving Shares About 74% Below June Peak *(sent=-0.9)*
- Aehr Test Systems Receives AI-Related Follow-on Order, EVP Sells Shares *(sent=0.4615384615384616)*
<!-- STAGE5_END -->
