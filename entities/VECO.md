---
ticker: VECO
name: "Veeco Instruments Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -91.07
quant_composite_score: 4.47
market_cap: 2419316012.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 8.03
s5_sv_pct: 54.64
s5_dtc: 6.93
s5_pc_vol: 0.412
s5_em_5d_pct: 10.45
s5_div: 0.02
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: d07eeee2055a4861215236f4b8e2805d9df94c6b55691f6fe580eeb7f681ddaa
---

# Veeco Instruments Inc. (VECO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -91.07 / 4.47 |
| Market Cap | $2.42B (Sweet Spot $2B-$80B: Yes) |
| Price | 39.57 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.017 / 1.319 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6696 / 0.7861 / 0.852 |
| Primary 0.45d Spread / OI / DTE | 100.85% / 0 / 60 |
| 25d Skew Norm / 5d Delta | 0.1728 / 0.1064 |
| 25d Call Wing (Spread / OI) | 173.33% / 0.0 |
| 25d Put Wing (Spread / OI) | 150.56% / 0.0 |
| Risk Note |  | convexity_gate: spread 100.9%; OI 0 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.03 | 54.64% | 6.93 | 0.4118 | 10.45% | 0.0197 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $58.67 was 44% above VECO's recorded price of $40.63 (3 analysts)
- **[medium] `price_sentiment_divergence`:** VECO price up 5.8% with significantly lower volume (0 vs 542.14K average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** VECO price up 4.7% with significantly lower volume (0 vs 544.95K average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Vicor Executives Sell Shares Amid Market Turbulence *(sent=-0.7272727272727273)*
- SEC Filings for Various Stocks *(sent=0.0)*
<!-- STAGE5_END -->
