---
ticker: GDS
name: "GDS Holdings Limited"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -77.9
quant_composite_score: 11.05
market_cap: 2431058888.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 9.54
s5_sv_pct: 60.68
s5_dtc: 4.97
s5_pc_vol: 5.466
s5_em_5d_pct: 12.44
s5_div: -0.1
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: c772f115430d912ea26670bec752cfbb772a045c4b3a708b521951cb3f962334
---

# GDS Holdings Limited (GDS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -77.90 / 11.05 |
| Market Cap | $2.43B (Sweet Spot $2B-$80B: Yes) |
| Price | 12.63 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.124 / 1.011 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7881 / 1.0250 / 0.769 |
| Primary 0.45d Spread / OI / DTE | 56.41% / 87 / 39 |
| 25d Skew Norm / 5d Delta | 0.0231 / 0.0197 |
| 25d Call Wing (Spread / OI) | 113.04% / 195.0 |
| 25d Put Wing (Spread / OI) | 120.00% / 382.0 |
| Risk Note |  | convexity_gate: spread 56.4%; OI 87 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-25 (days: -12, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (2.14%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-02 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 35% / -5.0 |
| 10-K Corpus / Degraded | 10710 chars / No |
| Customer Concentration | 80.0% |
| Primary Risk | High utilization (80%+), 100% committed capacity, and top-tier customer concentration (top 3 China clouds) create a strong revenue floor. Despite low AltmanZ, the business model is robust with no churn risk in the 30-60 DTE window. |
| Tribunal Summary | PUT thesis faces bear-trap risk from fortress-like operational metrics: 80%+ revenue from top 3 customers, 100% committed capacity, and historic utilization rates. Low AltmanZ reflects leverage, not operational fragility. Short squeeze risk elevated by 34% short volume and analyst divergence. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DLR]], [[EQIX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.54 | 60.68% | 4.97 | 5.4663 | 12.44% | -0.1 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.66 was 206% above GDS's recorded price of $12.63 (16 analysts)
- **[medium] `price_sentiment_divergence`:** GDS price up 2.7% with significantly lower volume (2.80M vs 5.64M average, 0.5x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** GDS shows unusual volume drop: 2.80M vs 5.64M average (0.5x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
