---
ticker: ARM
name: "Arm Holdings plc American Depositary Shares"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 31.24
quant_composite_score: 65.62
market_cap: 167936500000.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 8.1
s5_sv_pct: 56.1
s5_dtc: 3.29
s5_pc_vol: 0.921
s5_em_5d_pct: 11.41
s5_div: -0.018
s5_wc_mat: null
s5_updated: "2026-12-17"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: b20068f7066f5bfe098ca4705d48e9ada3615677e79fbb79b1edba871f866d00
---

# Arm Holdings plc American Depositary Shares (ARM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 31.24 / 65.62 |
| Market Cap | $167.94B (Sweet Spot $2B-$80B: No) |
| Price | 156.95 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / THIN_SHORT_WING |
| Bull / Bear Edge | 0.610 / 0.335 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7327 / 1.1048 / 0.663 |
| Primary 0.45d Spread / OI / DTE | 7.86% / 11 / 43 |
| 25d Skew Norm / 5d Delta | 0.0852 / -0.0249 |
| 25d Call Wing (Spread / OI) | 5.58% / 27.0 |
| 25d Put Wing (Spread / OI) | 14.58% / 19.0 |
| Risk Note |  | convexity_gate: OI 11 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 48, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (0.87%), QTUM (0.70%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.1 | 56.1% | 3.29 | 0.921 | 11.41% | -0.0176 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $267.73 was 56% above ARM's recorded price of $170.79 (40 analysts)
- **[medium] `price_sentiment_divergence`:** ARM price up 9.2% with significantly lower volume (0 vs 5.36M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** ARM price up 3.0% with significantly lower volume (0 vs 5.41M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
