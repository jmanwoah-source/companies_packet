---
ticker: GDS
name: "GDS Holdings Limited"
pillar: AI_INFRA
tier: MIRAGE_SHORT
net_score: -80.78
quant_composite_score: 9.61
market_cap: 2422857542.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "CLEAN_SHORT"
s5_d30: 0.0
s5_sv_pct: 72.41
s5_dtc: 4.97
s5_pc_vol: 0.472
s5_em_5d_pct: 12.58
s5_div: -0.008
s5_wc_mat: null
s5_updated: "2026-12-02"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/note_convexity
- action/clean_short
wiki_state_hash: 98075e80daba545bb97223be8859b2d70fc4b1072f82396e4cb2e794c6a07cb7
---

# GDS Holdings Limited (GDS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -80.78 / 9.61 |
| Market Cap | $2.42B (Sweet Spot $2B-$80B: Yes) |
| Price | 13.49 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.045 / 0.998 |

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

- Earnings: 2026-11-25 (days: -7, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `CLEAN_SHORT` | **Signal Hubs:** [[HUB_SIGNAL_CLEAN_SHORT]]
- **Sympathy Peers:** [[DLR]], [[EQIX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 72.41% | 4.97 | 0.4719 | 12.58% | -0.0083 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.95 sits 185% above current price $13.62 for GDS (16 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on GDS surged to 34% of volume, well above its 20-day avg of 20%
- **[medium] `sentiment_price_divergence`:** GDS sentiment reads bearish (-0.67) while the share price rose 0.4% on Nov 30
<!-- STAGE5_END -->
