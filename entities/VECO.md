---
ticker: VECO
name: "Veeco Instruments Inc."
pillar: SEMI_SUBSYSTEMS
tier: MIRAGE_SHORT
net_score: -79.88
quant_composite_score: 10.06
market_cap: 2335553997.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "CLEAN_SHORT"
s5_d30: -4.01
s5_sv_pct: 59.17
s5_dtc: 4.6
s5_pc_vol: 0.259
s5_em_5d_pct: 10.72
s5_div: -0.117
s5_wc_mat: null
s5_updated: "2026-12-02"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/note_convexity
- action/clean_short
wiki_state_hash: 6cf373261c066df80bad983537cdbfdfd310a296e75515e00485168265b7cdb6
---

# Veeco Instruments Inc. (VECO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -79.88 / 10.06 |
| Market Cap | $2.34B (Sweet Spot $2B-$80B: Yes) |
| Price | 38.20 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.050 / 0.981 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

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
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `CLEAN_SHORT` | **Signal Hubs:** [[HUB_SIGNAL_CLEAN_SHORT]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 59.17% | 4.6 | 0.2593 | 10.72% | -0.1167 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $58.67 sits 42% above current price $41.24 for VECO (3 analysts)
- **[medium] `sentiment_price_divergence`:** VECO sentiment reads bearish (-0.25) while the share price rose 5.4% on Nov 27
- **[medium] `price_sentiment_divergence`:** VECO price up 5.4% with significantly lower volume (385.88K vs 805.83K average, 0.5x), weak move that may not be sustainable

### Active Narratives
- Vicor Executives Sell Shares Amid Market Turbulence *(sent=-0.7272727272727273)*
- SEC Filings for Various Stocks *(sent=0.0)*
<!-- STAGE5_END -->
