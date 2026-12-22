---
ticker: VECO
name: "Veeco Instruments Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -85.77
quant_composite_score: 7.11
market_cap: 2419316012.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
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
wiki_state_hash: 3a5557d9839a0bd911711b373d731c5c634450dc3395fb469243dba357a07259
---

# Veeco Instruments Inc. (VECO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -85.77 / 7.11 |
| Market Cap | $2.42B (Sweet Spot $2B-$80B: Yes) |
| Price | 39.57 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.036 / 1.128 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7383 / 0.6881 / 1.073 |
| Primary 0.45d Spread / OI / DTE | 83.08% / 0 / 59 |
| 25d Skew Norm / 5d Delta | 0.0879 / 0.0215 |
| 25d Call Wing (Spread / OI) | 159.42% / 0.0 |
| 25d Put Wing (Spread / OI) | 160.00% / 1.0 |
| Risk Note |  | convexity_gate: spread 83.1%; OI 0 < 100 |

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
