---
ticker: OKLO
name: "Oklo Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 59.63
quant_composite_score: 79.82
market_cap: 4046400367.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "OK"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -19.08
s5_sv_pct: 57.95
s5_dtc: 4.54
s5_pc_vol: 0.207
s5_em_5d_pct: 10.72
s5_div: 0.068
s5_wc_mat: 0.727
s5_updated: "2026-12-25"
tags:
- pillar/energy_materials
- etf/ura
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 35c742c2b0238b8e2378b91d65a685d34aa81ba9780670ce2e0219d6b18ccefb
---

# Oklo Inc. (OKLO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 59.63 / 79.82 |
| Market Cap | $4.05B (Sweet Spot $2B-$80B: Yes) |
| Price | 20.72 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / OK |
| Bull / Bear Edge | 0.720 / 0.136 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8187 / 0.8910 / 0.919 |
| Primary 0.45d Spread / OI / DTE | 16.30% / 170 / 57 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 13.82% / 76.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: URA (4.17%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 14552 chars / No |
| Primary Risk | Pre-revenue stage with no customer concentration or WIP stall. Risk stems from binary regulatory execution and high IV premium (0.877) rather than fundamental dilution or churn. |
| Tribunal Summary | Strong balance sheet (AltmanZ 20.76) and clear path to commercialization (Groves-1 op, fuel control). However, zero revenue history and extreme options skew (99th percentile) suggest high volatility risk for a 30-60 DTE call. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[SMR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -19.08 | 57.95% | 4.54 | 0.2071 | 10.72% | 0.0681 | 0.727 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $46.78 was 125% above OKLO's recorded price of $20.72 (23 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on OKLO surged to 31% of volume, well above its 20-day avg of 18%
- **[medium] `options_pc_ratio_extreme`:** OKLO put/call volume ratio fell to the 4th percentile of its 1-year range (0.21): call activity is unusually dominant relative to this stock's own history.

### SEC Item 1A Risk Diff (10-Q 2026-11-06, mat=0.727)
- [MODIFIED] There are numerous factors that affect our business and operating results, many of which are beyond our control. Except as provided below, there are no material changes to the risk factors previously 
- [MODIFIED] Investor expectations regarding the growth of AI and data centers, their associated electricity requirements, and the role of nuclear energy in meeting those requirements may influence the trading pri

### Active Narratives
- Oklo Posts Q3 2026 Loss Narrower Than Expected, Revenue Above Estimates, Reserves Capacity for 27 Reactors *(sent=0.5384615384615384)*
- Oklo executives sell stock as shares trade far below their high *(sent=-0.375)*
<!-- STAGE5_END -->
