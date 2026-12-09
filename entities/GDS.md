---
ticker: GDS
name: "GDS Holdings Limited"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -81.86
quant_composite_score: 9.07
market_cap: 2431058888.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 13.56
s5_sv_pct: 64.02
s5_dtc: 4.97
s5_pc_vol: 0.247
s5_em_5d_pct: 13.54
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: ba47e6115d05730a84d1c8a511c1cabedecab580b66f74ffde4250d4ab94d73d
---

# GDS Holdings Limited (GDS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -81.86 / 9.07 |
| Market Cap | $2.43B (Sweet Spot $2B-$80B: Yes) |
| Price | 12.63 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.042 / 1.022 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 37 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 128.57% / 195.0 |
| 25d Put Wing (Spread / OI) | 40.00% / 382.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-25 (days: -14, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[DLR]], [[EQIX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 13.56 | 64.02% | 4.97 | 0.247 | 13.54% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.55 was 194% above GDS's recorded price of $13.09 (16 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on GDS surged to 182% of volume, well above its 20-day avg of 21%
- **[medium] `volume_drop_anomaly`:** GDS shows unusual volume drop: 2.14M vs 4.94M average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
