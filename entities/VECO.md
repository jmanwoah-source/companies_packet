---
ticker: VECO
name: "Veeco Instruments Inc."
pillar: SEMI_SUBSYSTEMS
tier: MIRAGE_SHORT
net_score: -87.31
quant_composite_score: 6.35
market_cap: 2335553997.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "CLEAN_SHORT"
s5_d30: 0.0
s5_sv_pct: 55.58
s5_dtc: 4.6
s5_pc_vol: 0.25
s5_em_5d_pct: 10.79
s5_div: 0.058
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/note_low_liq
- action/clean_short
wiki_state_hash: 8d9dd751c6ec4bc951ad1285a017523a65394e36b82afa5e41d8d00108a04cb8
---

# Veeco Instruments Inc. (VECO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -87.31 / 6.35 |
| Market Cap | $2.34B (Sweet Spot $2B-$80B: Yes) |
| Price | 38.20 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.033 / 1.177 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7489 / 0.8933 / 0.838 |
| Primary 0.45d Spread / OI / DTE | 106.25% / 1 / 46 |
| 25d Skew Norm / 5d Delta | 0.2735 / N/A |
| 25d Call Wing (Spread / OI) | 166.67% / 0.0 |
| 25d Put Wing (Spread / OI) | 177.53% / 0.0 |
| Risk Note |  | convexity_gate: spread 106.2%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 13900 chars / No |
| Primary Risk | Fortress balance sheet (Z=3.19) combined with surging backlog, positive 2027 guidance, and merger floor creates significant bear-trap risk for a short position. |
| Tribunal Summary | PUT thesis faces severe headwinds: Fortress balance sheet, strong AI-driven demand, growing backlog, and merger support. High probability of upside surprise or stability. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `CLEAN_SHORT` | **Signal Hubs:** [[HUB_SIGNAL_CLEAN_SHORT]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 55.58% | 4.6 | 0.25 | 10.79% | 0.0583 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $58.67 sits 53% above current price $38.20 for VECO (3 analysts)
- **[medium] `price_sentiment_divergence`:** VECO price up 5.4% with significantly lower volume (385.88K vs 805.83K average, 0.5x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** VECO shows unusual volume drop: 385.88K vs 805.83K average (0.5x normal), indicating decreased interest or consolidation phase

### Active Narratives
- Vicor Executives Sell Shares Amid Market Turbulence *(sent=-0.7272727272727273)*
- SEC Filings for Various Stocks *(sent=0.0)*
<!-- STAGE5_END -->
