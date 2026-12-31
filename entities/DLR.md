---
ticker: DLR
name: "Digital Realty Trust, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -60.92
quant_composite_score: 19.54
market_cap: 66074615641.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 7.44
s5_sv_pct: 42.45
s5_dtc: 3.44
s5_pc_vol: 0.361
s5_em_5d_pct: 3.78
s5_div: 0.379
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 2134fa7e8219458eb985d5b9cdcd5538938357305a2eac6cab94d1efda091110
---

# Digital Realty Trust, Inc. (DLR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -60.92 / 19.54 |
| Market Cap | $66.07B (Sweet Spot $2B-$80B: Yes) |
| Price | 174.65 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.205 / 0.806 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3249 / 0.3043 / 1.068 |
| Primary 0.45d Spread / OI / DTE | 12.77% / 3 / 50 |
| 25d Skew Norm / 5d Delta | 0.1022 / N/A |
| 25d Call Wing (Spread / OI) | 22.73% / 28.0 |
| 25d Put Wing (Spread / OI) | 35.66% / 155.0 |
| Risk Note |  | convexity_gate: OI 3 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (13.36%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[EQIX]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 7.44 | 42.45% | 3.44 | 0.3614 | 3.78% | 0.3792 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $221.91 was 30% above DLR's recorded price of $169.92 (33 analysts)
- **[medium] `price_sentiment_divergence`:** DLR price down 2.3% with significantly lower volume (0 vs 2.19M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** DLR sentiment reads bearish (-0.52) while the share price rose 0.6% on Dec 28
<!-- STAGE5_END -->
