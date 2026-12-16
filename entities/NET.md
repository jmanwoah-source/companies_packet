---
ticker: NET
name: "Cloudflare, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -67.43
quant_composite_score: 16.29
market_cap: 100593829922.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 76.02
s5_sv_pct: 46.54
s5_dtc: 2.46
s5_pc_vol: 0.824
s5_em_5d_pct: 10.24
s5_div: -0.212
s5_wc_mat: 0.216
s5_updated: "2026-12-16"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 44d96379cc69d833f9ac60ed9509a8544512108da490d152f9396cd2d334c6f9
---

# Cloudflare, Inc. (NET)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -67.43 / 16.29 |
| Market Cap | $100.59B (Sweet Spot $2B-$80B: No) |
| Price | 309.43 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.237 / 0.933 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6837 / 0.9928 / 0.689 |
| Primary 0.45d Spread / OI / DTE | 10.53% / 1077 / 30 |
| 25d Skew Norm / 5d Delta | 0.0840 / 0.0120 |
| 25d Call Wing (Spread / OI) | 16.22% / 3969.0 |
| 25d Put Wing (Spread / OI) | 11.76% / 1372.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (2.14%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | AltmanZ 10.91 indicates fortress balance sheet, creating severe bear-trap risk for a PUT trade despite weak fundamentals. |
| Tribunal Summary | Strong balance sheet (Z=10.91) and SaaS model provide downside cushion. High cash reserves prevent distress-driven collapse, risking short squeeze despite profitability issues. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 76.02 | 46.54% | 2.46 | 0.8237 | 10.24% | -0.212 | 0.216 |

### PRO Anomalies
- **[high] `analyst_rating_acceleration`:** 9 analyst rating actions on NET in the last 7 days (1 upgrade, 0 downgrades)
- **[medium] `sentisense_score_3std_deviation`:** NET SentiSense Score is significantly above, 3.1 standard deviations above baseline (current: 70.53, baseline: 3.79)
- **[medium] `mention_anomaly`:** NET experiencing significant mention volume spike: 186 mentions (2.3σ above its recent baseline)
<!-- STAGE5_END -->
