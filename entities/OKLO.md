---
ticker: OKLO
name: "Oklo Inc."
pillar: ENERGY_MATERIALS
tier: EMERGING_EDGE
net_score: 64.81
quant_composite_score: 82.41
market_cap: 4071788014.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -12.83
s5_sv_pct: 39.42
s5_dtc: 3.05
s5_pc_vol: 0.178
s5_em_5d_pct: 11.68
s5_div: 0.381
s5_wc_mat: 0.727
s5_updated: "2026-12-02"
tags:
- pillar/energy_materials
- etf/ura
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_convexity
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 75d56e859bcb4a5d48133bd0a60808199c92885dd9801440d5d7a4b0a587b717
---

# Oklo Inc. (OKLO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 64.81 / 82.41 |
| Market Cap | $4.07B (Sweet Spot $2B-$80B: Yes) |
| Price | 20.85 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.787 / 0.131 |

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
- Constituent ETFs: URA (4.39%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | 10-K explicitly states no binding PPAs and reliance on non-binding LOIs which may be rescinded, creating high execution risk for CALL thesis. |
| Tribunal Summary | CALL setup faces severe thesis risk: 10-K confirms no binding revenue contracts, only non-binding LOIs (Meta, Eielson) that can be rescinded. HALEU supply chain is immature. Thin options liquidity (IV 0.87) amplifies downside if catalysts delay. Fundamental loss profile (Piotroski 3/9) further weakens conviction. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[SMR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -12.83 | 39.42% | 3.05 | 0.1778 | 11.68% | 0.3811 | 0.727 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SMR]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $55.43 sits 140% above current price $23.06 for OKLO (21 analysts)
- **[medium] `options_pc_ratio_extreme`:** OKLO put/call volume ratio fell to the 2nd percentile of its 1-year range (0.18): call activity is unusually dominant relative to this stock's own history.
- **[medium] `options_skew_extreme`:** OKLO 25-delta skew steepened to the 99th percentile of its 1-year range: demand for downside protection is unusually strong.

### SEC Item 1A Risk Diff (10-Q 2026-11-06, mat=0.727)
- [MODIFIED] There are numerous factors that affect our business and operating results, many of which are beyond our control. Except as provided below, there are no material changes to the risk factors previously 
- [MODIFIED] Investor expectations regarding the growth of AI and data centers, their associated electricity requirements, and the role of nuclear energy in meeting those requirements may influence the trading pri
<!-- STAGE5_END -->
