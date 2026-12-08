---
ticker: OKLO
name: "Oklo Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 59.23
quant_composite_score: 79.62
market_cap: 3858922358.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 11.73
s5_sv_pct: 38.55
s5_dtc: 3.05
s5_pc_vol: 0.459
s5_em_5d_pct: 13.13
s5_div: 0.208
s5_wc_mat: 0.727
s5_updated: "2026-12-08"
tags:
- pillar/energy_materials
- etf/ura
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 17b80d1f098e1eea26a2d500409cea20f88154dd469b97a56e431e168bc7fe8a
---

# Oklo Inc. (OKLO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 59.23 / 79.62 |
| Market Cap | $3.86B (Sweet Spot $2B-$80B: Yes) |
| Price | 19.76 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.695 / 0.116 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.9297 / 0.9835 / 0.945 |
| Primary 0.45d Spread / OI / DTE | 5.68% / 2022 / 38 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 4.51% / 6296.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: URA (4.49%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 14552 chars / No |
| Primary Risk | Pre-revenue stage with no customer concentration or WIP stall. Risk stems from binary regulatory execution and high IV premium (0.877) rather than fundamental dilution or churn. |
| Tribunal Summary | Strong balance sheet (AltmanZ 20.76) and clear path to commercialization (Groves-1 op, fuel control). However, zero revenue history and extreme options skew (99th percentile) suggest high volatility risk for a 30-60 DTE call. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[SMR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 11.73 | 38.55% | 3.05 | 0.4594 | 13.13% | 0.2085 | 0.727 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $55.43 was 199% above OKLO's recorded price of $18.52 (21 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on OKLO surged to 72% of volume, well above its 20-day avg of 18%
- **[medium] `sentiment_price_divergence`:** OKLO sentiment reads bullish (0.42) while the share price fell 1.9% on Dec 7

### SEC Item 1A Risk Diff (10-Q 2026-11-06, mat=0.727)
- [MODIFIED] There are numerous factors that affect our business and operating results, many of which are beyond our control. Except as provided below, there are no material changes to the risk factors previously 
- [MODIFIED] Investor expectations regarding the growth of AI and data centers, their associated electricity requirements, and the role of nuclear energy in meeting those requirements may influence the trading pri

### Active Narratives
- Oklo Posts Q3 2026 Loss Narrower Than Expected, Revenue Above Estimates, Reserves Capacity for 27 Reactors *(sent=0.5384615384615384)*
- Oklo executives sell stock as shares trade far below their high *(sent=-0.375)*
<!-- STAGE5_END -->
