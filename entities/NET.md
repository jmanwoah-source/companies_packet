---
ticker: NET
name: "Cloudflare, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -77.83
quant_composite_score: 11.08
market_cap: 100593829922.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -20.08
s5_sv_pct: 37.88
s5_dtc: 2.46
s5_pc_vol: 1.135
s5_em_5d_pct: 9.76
s5_div: -0.145
s5_wc_mat: 0.216
s5_updated: "2026-12-17"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 79706bd4d3ee5f61b92952395ed7c14ea142a4f346cfe5fa991ac1306f5dae8b
---

# Cloudflare, Inc. (NET)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -77.83 / 11.08 |
| Market Cap | $100.59B (Sweet Spot $2B-$80B: No) |
| Price | 309.43 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.170 / 1.055 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6328 / 0.9826 / 0.644 |
| Primary 0.45d Spread / OI / DTE | 11.00% / 2 / 43 |
| 25d Skew Norm / 5d Delta | 0.0613 / -0.0107 |
| 25d Call Wing (Spread / OI) | 18.09% / 6.0 |
| 25d Put Wing (Spread / OI) | 13.94% / 6.0 |
| Risk Note |  | convexity_gate: OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 54, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -20.08 | 37.88% | 2.46 | 1.1352 | 9.76% | -0.1454 | 0.216 |

### PRO Anomalies
- **[high] `analyst_rating_acceleration`:** 10 analyst rating actions on NET in the last 7 days (1 upgrade, 0 downgrades)
- **[medium] `sentisense_score_3std_deviation`:** NET SentiSense Score is significantly above, 3.2 standard deviations above baseline (current: 72.50, baseline: 3.80)
- **[medium] `mention_anomaly`:** NET experiencing significant mention volume spike: 203 mentions (2.5σ above its recent baseline)
<!-- STAGE5_END -->
