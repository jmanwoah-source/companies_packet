---
ticker: KLAC
name: "KLA Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 28.71
quant_composite_score: 64.35
market_cap: 189776478658.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -12.58
s5_sv_pct: 28.48
s5_dtc: 1.5
s5_pc_vol: 0.976
s5_em_5d_pct: 9.62
s5_div: -0.236
s5_wc_mat: 0.826
s5_updated: "2026-12-09"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 31550ba26a00f79a42556a92acc3f1434a71b4fa28ee35ce7ed29ac80f6bd936
---

# KLA Corporation (KLAC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 28.71 / 64.35 |
| Market Cap | $189.78B (Sweet Spot $2B-$80B: No) |
| Price | 145.65 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.665 / 0.414 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5892 / 0.8980 / 0.656 |
| Primary 0.45d Spread / OI / DTE | 32.34% / 1255 / 37 |
| 25d Skew Norm / 5d Delta | 0.1979 / 0.1619 |
| 25d Call Wing (Spread / OI) | 45.75% / 558.0 |
| 25d Put Wing (Spread / OI) | 11.27% / 667.0 |
| Risk Note |  | convexity_gate: spread 32.3% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (4.66%), QTUM (0.95%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AMAT]], [[FORM]], [[LRCX]], [[ONTO]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -12.58 | 28.48% | 1.5 | 0.9758 | 9.62% | -0.2361 | 0.826 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ONTO]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** KLAC sentiment reads bullish (0.65) while the share price fell 0.7% on Dec 8
- **[high] `short_volume_ratio_spike`:** Short selling pressure on KLAC surged to 72% of volume, well above its 20-day avg of 9%
- **[medium] `analyst_target_divergence`:** Analyst mean target $215.00 was 53% above KLAC's recorded price of $139.71 (26 analysts)

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.826)
- [MODIFIED] ITEM 1A. RISK FACTORS Other than the risk factor listed below, there have been no material changes in our risk factors since our Annual Report on Form 10-K for the fiscal year ended June 30, 2026. Ref
<!-- STAGE5_END -->
