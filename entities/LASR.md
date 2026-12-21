---
ticker: LASR
name: "nLIGHT, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 81.71
quant_composite_score: 90.86
market_cap: 2668286462.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 18.22
s5_sv_pct: 60.77
s5_dtc: 2.65
s5_pc_vol: 1.744
s5_em_5d_pct: 8.52
s5_div: 0.078
s5_wc_mat: 0.056
s5_updated: "2026-12-18"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 593f1e94724834bba9d0eef15d5653cf55e6876348f5669e761d7dd8251c806a
---

# nLIGHT, Inc. (LASR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 81.71 / 90.86 |
| Market Cap | $2.67B (Sweet Spot $2B-$80B: Yes) |
| Price | 45.82 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.016 / 0.040 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5959 / 1.0732 / 0.555 |
| Primary 0.45d Spread / OI / DTE | 35.66% / 2 / 60 |
| 25d Skew Norm / 5d Delta | 0.0354 / -0.0443 |
| 25d Call Wing (Spread / OI) | 41.10% / 3.0 |
| 25d Put Wing (Spread / OI) | 29.41% / 0.0 |
| Risk Note |  | convexity_gate: spread 35.7%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 18.22 | 60.77% | 2.65 | 1.7439 | 8.52% | 0.0783 | 0.056 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $57.00 was 31% above LASR's recorded price of $43.46 (8 analysts)
- **[medium] `sentiment_price_divergence`:** LASR sentiment reads bearish (-0.50) while the share price rose 4.7% on Dec 17
- **[medium] `options_pc_ratio_extreme`:** LASR put/call volume ratio reached the 96th percentile of its 1-year range (1.74): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
