---
ticker: VECO
name: "Veeco Instruments Inc."
pillar: SEMI_SUBSYSTEMS
tier: MIRAGE_SHORT
net_score: -83.16
quant_composite_score: 8.42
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
s5_d30: -8.03
s5_sv_pct: 52.51
s5_dtc: 4.6
s5_pc_vol: 0.438
s5_em_5d_pct: 11.68
s5_div: 0.078
s5_wc_mat: null
s5_updated: "2026-12-01"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/note_low_liq
- action/clean_short
wiki_state_hash: 5dc52971e42bcdc6afcddb99f909055ed31a6a3940849acc25a7ae981614959e
---

# Veeco Instruments Inc. (VECO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -83.16 / 8.42 |
| Market Cap | $2.34B (Sweet Spot $2B-$80B: Yes) |
| Price | 38.20 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.114 / 1.128 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7134 / 0.8633 / 0.826 |
| Primary 0.45d Spread / OI / DTE | 90.32% / 0 / 45 |
| 25d Skew Norm / 5d Delta | 0.0041 / N/A |
| 25d Call Wing (Spread / OI) | 126.15% / 51.0 |
| 25d Put Wing (Spread / OI) | 145.95% / 0.0 |
| Risk Note |  | convexity_gate: spread 90.3%; OI 0 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `CLEAN_SHORT` | **Signal Hubs:** [[HUB_SIGNAL_CLEAN_SHORT]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.03 | 52.51% | 4.6 | 0.4375 | 11.68% | 0.0778 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $58.67 sits 46% above current price $40.06 for VECO (3 analysts)
- **[medium] `sentiment_price_divergence`:** VECO sentiment reads bearish (-0.25) while the share price rose 5.4% on Nov 27
- **[medium] `price_sentiment_divergence`:** VECO price up 5.4% with significantly lower volume (385.88K vs 805.83K average, 0.5x), weak move that may not be sustainable

### Active Narratives
- Vicor Executives Sell Shares Amid Market Turbulence *(sent=-0.7272727272727273)*
- SEC Filings for Various Stocks *(sent=0.0)*
<!-- STAGE5_END -->
