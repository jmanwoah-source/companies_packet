---
ticker: KLAC
name: "KLA Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 22.47
quant_composite_score: 61.24
market_cap: 185150962014.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -22.94
s5_sv_pct: 35.84
s5_dtc: 1.84
s5_pc_vol: 0.583
s5_em_5d_pct: 9.28
s5_div: 0.109
s5_wc_mat: 0.826
s5_updated: "2026-12-17"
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
wiki_state_hash: cccc579fc65931fafca1ebde24888371b3e6b56acb22732605d1a382710b8c9e
---

# KLA Corporation (KLAC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 22.47 / 61.24 |
| Market Cap | $185.15B (Sweet Spot $2B-$80B: No) |
| Price | 142.10 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.561 / 0.367 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6285 / 0.9313 / 0.675 |
| Primary 0.45d Spread / OI / DTE | 22.68% / 18 / 43 |
| 25d Skew Norm / 5d Delta | 0.1895 / 0.0091 |
| 25d Call Wing (Spread / OI) | 44.71% / 5.0 |
| 25d Put Wing (Spread / OI) | 37.93% / 2.0 |
| Risk Note |  | convexity_gate: spread 22.7%; OI 18 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (4.67%), QTUM (0.91%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AMAT]], [[FORM]], [[LRCX]], [[ONTO]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -22.94 | 35.84% | 1.84 | 0.5829 | 9.28% | 0.109 | 0.826 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ONTO]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $210.00 was 49% above KLAC's recorded price of $140.91 (26 analysts)
- **[medium] `price_sentiment_divergence`:** KLAC price up 6.2% with significantly lower volume (0 vs 11.00M average, 0.0x), weak move that may not be sustainable
- **[medium] `politician_buy_cluster`:** 3 members of Congress disclosed purchases of $KLAC in the past 30 days (2 Dems, 1 Rep); trades dated 2026-04-21 to 2026-11-20

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.826)
- [MODIFIED] ITEM 1A. RISK FACTORS Other than the risk factor listed below, there have been no material changes in our risk factors since our Annual Report on Form 10-K for the fiscal year ended June 30, 2026. Ref
<!-- STAGE5_END -->
