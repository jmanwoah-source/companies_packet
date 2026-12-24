---
ticker: OKLO
name: "Oklo Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 53.24
quant_composite_score: 76.62
market_cap: 4274889191.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "OK"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.8
s5_sv_pct: 57.2
s5_dtc: 4.32
s5_pc_vol: 0.179
s5_em_5d_pct: 11.13
s5_div: 0.105
s5_wc_mat: 0.727
s5_updated: "2026-12-24"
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
wiki_state_hash: 5eff43a41f6923d9a3b7721acba39795ab891da7bdc86d6a00924fbb60f42c6c
---

# Oklo Inc. (OKLO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 53.24 / 76.62 |
| Market Cap | $4.27B (Sweet Spot $2B-$80B: Yes) |
| Price | 21.89 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / OK |
| Bull / Bear Edge | 0.686 / 0.181 |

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
- Constituent ETFs: URA (4.22%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 14552 chars / No |
| Primary Risk | Pre-revenue stage with no customer concentration or WIP stall. Risk stems from binary regulatory execution and high IV premium (0.877) rather than fundamental dilution or churn. |
| Tribunal Summary | Strong balance sheet (AltmanZ 20.76) and clear path to commercialization (Groves-1 op, fuel control). However, zero revenue history and extreme options skew (99th percentile) suggest high volatility risk for a 30-60 DTE call. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[SMR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.8 | 57.2% | 4.32 | 0.1794 | 11.13% | 0.1052 | 0.727 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $46.78 was 128% above OKLO's recorded price of $20.48 (23 analysts)
- **[medium] `options_pc_ratio_extreme`:** OKLO put/call volume ratio fell to the 3rd percentile of its 1-year range (0.18): call activity is unusually dominant relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** OKLO price down 6.8% with significantly lower volume (0 vs 9.28M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-06, mat=0.727)
- [MODIFIED] There are numerous factors that affect our business and operating results, many of which are beyond our control. Except as provided below, there are no material changes to the risk factors previously 
- [MODIFIED] Investor expectations regarding the growth of AI and data centers, their associated electricity requirements, and the role of nuclear energy in meeting those requirements may influence the trading pri

### Active Narratives
- Oklo Posts Q3 2026 Loss Narrower Than Expected, Revenue Above Estimates, Reserves Capacity for 27 Reactors *(sent=0.5384615384615384)*
- Oklo executives sell stock as shares trade far below their high *(sent=-0.375)*
<!-- STAGE5_END -->
