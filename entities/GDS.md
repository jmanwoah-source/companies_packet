---
ticker: GDS
name: "GDS Holdings Limited"
pillar: AI_INFRA
tier: MIRAGE_SHORT
net_score: -74.7
quant_composite_score: 12.65
market_cap: 2422857542.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 34.09
s5_dtc: 4.97
s5_pc_vol: 0.185
s5_em_5d_pct: 13.06
s5_div: 0.28
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/note_convexity
wiki_state_hash: ccc6fd030f1ee198bb377f1010685f4171193097ffe552a5b27808d8985a26f3
---

# GDS Holdings Limited (GDS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -74.70 / 12.65 |
| Market Cap | $2.42B (Sweet Spot $2B-$80B: Yes) |
| Price | 13.49 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.058 / 0.879 |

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

- Earnings: 2026-11-25 (days: -9, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (2.30%)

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
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DLR]], [[EQIX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 34.09% | 4.97 | 0.1852 | 13.06% | 0.28 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.93 was 188% above GDS's $13.50 price on Dec 4 (16 analysts)
- **[medium] `price_sentiment_divergence`:** GDS price up 2.7% with significantly lower volume (2.80M vs 5.64M average, 0.5x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** GDS shows unusual volume drop: 2.80M vs 5.64M average (0.5x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
