---
ticker: VECO
name: "Veeco Instruments Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -79.79
quant_composite_score: 10.1
market_cap: 2214190786.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -21.57
s5_sv_pct: 48.03
s5_dtc: 10.39
s5_pc_vol: 0.0
s5_em_5d_pct: 11.48
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 27774b584473d3b5b1e0972650b20951f0bbdb2fa4ceced15ab573c584b8467d
---

# Veeco Instruments Inc. (VECO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -79.79 / 10.10 |
| Market Cap | $2.21B (Sweet Spot $2B-$80B: Yes) |
| Price | 36.22 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.009 / 0.938 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.7402 / 0.6262 / 1.182 |
| Primary 0.45d Spread / OI / DTE | 101.64% / 0 / 51 |
| 25d Skew Norm / 5d Delta | 0.2081 / 0.2919 |
| 25d Call Wing (Spread / OI) | 188.89% / 0.0 |
| 25d Put Wing (Spread / OI) | 194.94% / 0.0 |
| Risk Note |  | convexity_gate: spread 101.6%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-24 (days: 56, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -21.57 | 48.03% | 10.39 | 0.0 | 11.48% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $58.67 was 61% above VECO's recorded price of $36.29 (3 analysts)
- **[medium] `price_sentiment_divergence`:** VECO price down 2.3% with significantly lower volume (124.47K vs 559.91K average, 0.2x), weak move that may not be sustainable
- **[high] `volume_drop_anomaly`:** VECO shows unusual volume drop: 124.47K vs 559.91K average (0.2x normal), indicating decreased interest or consolidation phase

### Active Narratives
- Vicor Executives Sell Shares Amid Market Turbulence *(sent=-0.7272727272727273)*
- SEC Filings for Various Stocks *(sent=0.0)*
<!-- STAGE5_END -->
