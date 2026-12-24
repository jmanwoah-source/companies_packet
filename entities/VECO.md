---
ticker: VECO
name: "Veeco Instruments Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -74.8
quant_composite_score: 12.6
market_cap: 2419316012.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -22.23
s5_sv_pct: 58.83
s5_dtc: 6.93
s5_pc_vol: 0.0
s5_em_5d_pct: 9.62
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 171125136f79eb5c4ee06982126e67e02219cbfefa45b81124daf117c2e553be
---

# Veeco Instruments Inc. (VECO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -74.80 / 12.60 |
| Market Cap | $2.42B (Sweet Spot $2B-$80B: Yes) |
| Price | 39.57 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.044 / 0.867 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.8408 / 0.6712 / 1.253 |
| Primary 0.45d Spread / OI / DTE | 78.26% / 0 / 57 |
| 25d Skew Norm / 5d Delta | -0.0838 / N/A |
| 25d Call Wing (Spread / OI) | 172.41% / 0.0 |
| 25d Put Wing (Spread / OI) | 156.92% / 1.0 |
| Risk Note |  | convexity_gate: spread 78.3%; OI 0 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -22.23 | 58.83% | 6.93 | 0.0 | 9.62% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $58.67 was 58% above VECO's recorded price of $37.07 (3 analysts)
- **[medium] `price_sentiment_divergence`:** VECO price up 2.4% with lower than average volume (357.90K vs 590.17K average, 0.6x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** VECO price down 7.7% with significantly lower volume (0 vs 595.87K average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Vicor Executives Sell Shares Amid Market Turbulence *(sent=-0.7272727272727273)*
- SEC Filings for Various Stocks *(sent=0.0)*
<!-- STAGE5_END -->
