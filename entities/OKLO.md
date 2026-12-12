---
ticker: OKLO
name: "Oklo Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 69.32
quant_composite_score: 84.66
market_cap: 3540600321.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -54.91
s5_sv_pct: 36.83
s5_dtc: 4.32
s5_pc_vol: 1.567
s5_em_5d_pct: 13.47
s5_div: 0.076
s5_wc_mat: 0.727
s5_updated: "2026-12-11"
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
- signal/sympathy_lag
wiki_state_hash: ab281e3012c0399bd9f63d5db79a2e4cc49c3063e55421206b7aa360e94816d1
---

# Oklo Inc. (OKLO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 69.32 / 84.66 |
| Market Cap | $3.54B (Sweet Spot $2B-$80B: Yes) |
| Price | 18.13 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.838 / 0.112 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.9224 / 0.8482 / 1.087 |
| Primary 0.45d Spread / OI / DTE | 6.55% / 2698 / 35 |
| 25d Skew Norm / 5d Delta | 0.0085 / -0.0593 |
| 25d Call Wing (Spread / OI) | 7.59% / 3208.0 |
| 25d Put Wing (Spread / OI) | 5.48% / 4505.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: URA (3.93%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 14552 chars / No |
| Primary Risk | Pre-revenue stage with no customer concentration or WIP stall. Risk stems from binary regulatory execution and high IV premium (0.877) rather than fundamental dilution or churn. |
| Tribunal Summary | Strong balance sheet (AltmanZ 20.76) and clear path to commercialization (Groves-1 op, fuel control). However, zero revenue history and extreme options skew (99th percentile) suggest high volatility risk for a 30-60 DTE call. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[SMR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -54.91 | 36.83% | 4.32 | 1.5673 | 13.47% | 0.0763 | 0.727 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SMR]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.59 was 174% above OKLO's recorded price of $18.40 (22 analysts)
- **[medium] `sentiment_price_divergence`:** OKLO sentiment reads bullish (0.08) while the share price fell 6.6% on Dec 10
- **[high] `options_pc_ratio_extreme`:** OKLO put/call volume ratio reached the 99th percentile of its 1-year range (1.57): put activity is unusually heavy relative to this stock's own history.

### SEC Item 1A Risk Diff (10-Q 2026-11-06, mat=0.727)
- [MODIFIED] There are numerous factors that affect our business and operating results, many of which are beyond our control. Except as provided below, there are no material changes to the risk factors previously 
- [MODIFIED] Investor expectations regarding the growth of AI and data centers, their associated electricity requirements, and the role of nuclear energy in meeting those requirements may influence the trading pri

### Active Narratives
- Oklo Posts Q3 2026 Loss Narrower Than Expected, Revenue Above Estimates, Reserves Capacity for 27 Reactors *(sent=0.5384615384615384)*
- Oklo executives sell stock as shares trade far below their high *(sent=-0.375)*
<!-- STAGE5_END -->
