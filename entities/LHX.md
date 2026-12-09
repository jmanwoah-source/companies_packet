---
ticker: LHX
name: "L3Harris Technologies, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 43.86
quant_composite_score: 71.93
market_cap: 50302200150.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 10.49
s5_sv_pct: 43.64
s5_dtc: 2.39
s5_pc_vol: 0.232
s5_em_5d_pct: 3.78
s5_div: -0.028
s5_wc_mat: 0.981
s5_updated: "2026-12-09"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 328a25e5de45179006dda4c93e7134da67422368c3272d595f22432a9a85f3d7
---

# L3Harris Technologies, Inc. (LHX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 43.86 / 71.93 |
| Market Cap | $50.30B (Sweet Spot $2B-$80B: Yes) |
| Price | 270.15 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.564 / 0.164 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2969 / 0.2557 / 1.161 |
| Primary 0.45d Spread / OI / DTE | 41.10% / 239 / 37 |
| 25d Skew Norm / 5d Delta | 0.0502 / 0.0755 |
| 25d Call Wing (Spread / OI) | 42.25% / 519.0 |
| 25d Put Wing (Spread / OI) | 73.29% / 210.0 |
| Risk Note |  | convexity_gate: spread 41.1% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-28 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (4.26%), JEDI (1.00%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[GD]], [[LDOS]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.49 | 43.64% | 2.39 | 0.2316 | 3.78% | -0.0282 | 0.981 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $329.00 was 25% above LHX's recorded price of $262.01 (21 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on LHX surged to 158% of volume, well above its 20-day avg of 16%
- **[medium] `sentiment_price_divergence`:** LHX sentiment reads bullish (0.69) while the share price fell 0.8% on Dec 7

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.981)
- [MODIFIED] Investors should carefully review and consider the information regarding certain factors that could materially affect our business, results of operations, financial condition, cash flows and equity as
<!-- STAGE5_END -->
