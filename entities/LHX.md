---
ticker: LHX
name: "L3Harris Technologies, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 42.07
quant_composite_score: 71.03
market_cap: 49508983890.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 50.39
s5_sv_pct: 54.1
s5_dtc: 3.01
s5_pc_vol: 0.357
s5_em_5d_pct: 3.85
s5_div: -0.342
s5_wc_mat: 0.981
s5_updated: "2026-12-17"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 3fc83a92fc4f37a694b974ea3bdbc73476c3bf626e0dd104efb6039b644bd770
---

# L3Harris Technologies, Inc. (LHX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 42.07 / 71.03 |
| Market Cap | $49.51B (Sweet Spot $2B-$80B: Yes) |
| Price | 265.89 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.514 / 0.133 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2891 / 0.2182 / 1.325 |
| Primary 0.45d Spread / OI / DTE | 30.87% / 1 / 43 |
| 25d Skew Norm / 5d Delta | 0.0481 / -0.0430 |
| 25d Call Wing (Spread / OI) | 51.16% / 1.0 |
| 25d Put Wing (Spread / OI) | 112.06% / 0.0 |
| Risk Note |  | convexity_gate: spread 30.9%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-28 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (4.15%), JEDI (1.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[GD]], [[LDOS]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 50.39 | 54.1% | 3.01 | 0.3568 | 3.85% | -0.3421 | 0.981 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $324.48 was 26% above LHX's recorded price of $256.42 (21 analysts)
- **[medium] `sentiment_price_divergence`:** LHX sentiment reads bullish (0.22) while the share price fell 2.2% on Dec 16
- **[medium] `options_skew_extreme`:** LHX 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.981)
- [MODIFIED] Investors should carefully review and consider the information regarding certain factors that could materially affect our business, results of operations, financial condition, cash flows and equity as
<!-- STAGE5_END -->
