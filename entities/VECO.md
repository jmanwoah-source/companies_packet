---
ticker: VECO
name: "Veeco Instruments Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -83.54
quant_composite_score: 8.23
market_cap: 2420538816.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.11
s5_sv_pct: 59.96
s5_dtc: 4.6
s5_pc_vol: 1.0
s5_em_5d_pct: 10.45
s5_div: -0.105
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: abfc7cbbfca830d27726d6d31beca8b51f11d5ef2bb20cac5b0a93eda3adb03d
---

# Veeco Instruments Inc. (VECO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -83.54 / 8.23 |
| Market Cap | $2.42B (Sweet Spot $2B-$80B: Yes) |
| Price | 39.59 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.080 / 1.105 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7523 / 0.7458 / 1.009 |
| Primary 0.45d Spread / OI / DTE | 129.82% / 2 / 38 |
| 25d Skew Norm / 5d Delta | -0.3864 / -0.3905 |
| 25d Call Wing (Spread / OI) | 194.94% / 0.0 |
| 25d Put Wing (Spread / OI) | 66.67% / 7.0 |
| Risk Note |  | convexity_gate: spread 129.8%; OI 2 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.11 | 59.96% | 4.6 | 1.0 | 10.45% | -0.105 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $58.67 was 52% above VECO's recorded price of $38.56 (3 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on VECO surged to 255% of volume, well above its 20-day avg of 18%
- **[medium] `price_sentiment_divergence`:** VECO price down 2.6% with lower than average volume (383.34K vs 659.50K average, 0.6x), weak move that may not be sustainable

### Active Narratives
- Vicor Executives Sell Shares Amid Market Turbulence *(sent=-0.7272727272727273)*
- SEC Filings for Various Stocks *(sent=0.0)*
<!-- STAGE5_END -->
