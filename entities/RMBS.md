---
ticker: RMBS
name: "Rambus Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 92.99
quant_composite_score: 96.49
market_cap: 8312791520.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 4.01
s5_sv_pct: 46.95
s5_dtc: 2.52
s5_pc_vol: 0.64
s5_em_5d_pct: 10.24
s5_div: 0.11
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: c220b4a3c040c27e60d05de1a403dff587696a86c89d80ca631267b2da09efa1
---

# Rambus Inc. (RMBS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 92.99 / 96.49 |
| Market Cap | $8.31B (Sweet Spot $2B-$80B: Yes) |
| Price | 77.62 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 1.426 / 0.017 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7836 / 1.0226 / 0.766 |
| Primary 0.45d Spread / OI / DTE | 17.05% / 172 / 39 |
| 25d Skew Norm / 5d Delta | 0.0770 / -0.0977 |
| 25d Call Wing (Spread / OI) | 40.78% / 90.0 |
| 25d Put Wing (Spread / OI) | 17.28% / 260.0 |
| Risk Note |  | convexity_gate: spread 17.1% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.72%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 9722 chars / No |
| Primary Risk | No dilution, churn, or inventory stall detected. Strong fundamentals and clear AI tailwinds support bullish thesis. |
| Tribunal Summary | Bull trap risk is low. Financials are pristine with record results. Main risk is valuation or macro tariff impact on intl revenue (84%), but no fundamental deterioration or dilution signals present. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ALAB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 46.95% | 2.52 | 0.6402 | 10.24% | 0.11 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** RMBS sentiment reads bullish (0.20) while the share price fell 7.7% on Dec 4
- **[medium] `analyst_target_divergence`:** Analyst mean target $140.57 was 81% above RMBS's recorded price of $77.62 (7 analysts)
- **[medium] `analyst_called_it`:** RMBS rose 22.1% over the 5 sessions to Dec 3. Mehdi Hosseini at Susquehanna raised its price target to $103 on Oct 27, 29 days before the move began. Of the 3 firms that published a price target on RMBS in the 90 days before the move, 1 had revised upward, 1 had revised downward and 1 left targets unchanged.

### Active Narratives
- Tesla and Lumentum Shares Surge Amid Analyst Upgrades and Buy Ratings *(sent=0.5454545454545454)*
<!-- STAGE5_END -->
