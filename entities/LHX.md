---
ticker: LHX
name: "L3Harris Technologies, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 56.29
quant_composite_score: 78.14
market_cap: 50302200150.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 29.44
s5_sv_pct: 27.51
s5_dtc: 3.01
s5_pc_vol: 0.168
s5_em_5d_pct: 3.71
s5_div: -0.109
s5_wc_mat: 0.981
s5_updated: "2026-12-10"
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
- signal/sympathy_lag
wiki_state_hash: 9d79e392d079a41923dd8de6fe0dd226902fddc39c99628db87ebb69e0923592
---

# L3Harris Technologies, Inc. (LHX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 56.29 / 78.14 |
| Market Cap | $50.30B (Sweet Spot $2B-$80B: Yes) |
| Price | 270.15 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.756 / 0.215 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2837 / 0.2482 / 1.143 |
| Primary 0.45d Spread / OI / DTE | 30.14% / 236 / 36 |
| 25d Skew Norm / 5d Delta | 0.0338 / 0.0591 |
| 25d Call Wing (Spread / OI) | 41.03% / 526.0 |
| 25d Put Wing (Spread / OI) | 81.69% / 210.0 |
| Risk Note |  | convexity_gate: spread 30.1% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-28 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (4.26%), JEDI (1.00%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GD]], [[LDOS]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 29.44 | 27.51% | 3.01 | 0.1675 | 3.71% | -0.1092 | 0.981 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LDOS]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on LHX surged to 60% of volume, well above its 20-day avg of 16%
- **[medium] `sentiment_price_divergence`:** LHX sentiment reads bullish (0.68) while the share price fell 0.4% on Dec 9
- **[medium] `analyst_target_divergence`:** Analyst mean target $329.00 was 25% above LHX's recorded price of $262.01 (21 analysts)

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.981)
- [MODIFIED] Investors should carefully review and consider the information regarding certain factors that could materially affect our business, results of operations, financial condition, cash flows and equity as
<!-- STAGE5_END -->
