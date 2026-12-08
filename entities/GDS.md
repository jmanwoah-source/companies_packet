---
ticker: GDS
name: "GDS Holdings Limited"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -80.59
quant_composite_score: 9.71
market_cap: 2431058888.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 13.56
s5_sv_pct: 65.59
s5_dtc: 4.97
s5_pc_vol: 0.396
s5_em_5d_pct: 12.1
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-08"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
wiki_state_hash: 4f3a07fad4e357bba58ed9c8de14c82d764c40fa89ff4d5384e2b6dff2953ad4
---

# GDS Holdings Limited (GDS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -80.59 / 9.71 |
| Market Cap | $2.43B (Sweet Spot $2B-$80B: Yes) |
| Price | 12.63 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.109 / 1.056 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.9344 / 1.0250 / 0.912 |
| Primary 0.45d Spread / OI / DTE | 44.90% / 87 / 38 |
| 25d Skew Norm / 5d Delta | -0.0230 / -0.0264 |
| 25d Call Wing (Spread / OI) | 109.09% / 195.0 |
| 25d Put Wing (Spread / OI) | 61.54% / 382.0 |
| Risk Note |  | convexity_gate: spread 44.9%; OI 87 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-25 (days: -13, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[DLR]], [[EQIX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 13.56 | 65.59% | 4.97 | 0.3956 | 12.1% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.56 was 195% above GDS's recorded price of $13.04 (16 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on GDS surged to 338% of volume, well above its 20-day avg of 20%
- **[medium] `sentiment_price_divergence`:** GDS sentiment reads bullish (0.33) while the share price fell 1.4% on Dec 7
<!-- STAGE5_END -->
