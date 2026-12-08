---
ticker: CGNX
name: "Cognex Corporation"
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 16.09
quant_composite_score: 58.05
market_cap: 8417216220.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 14.64
s5_sv_pct: 36.26
s5_dtc: 2.26
s5_pc_vol: 0.719
s5_em_5d_pct: 6.94
s5_div: 0.332
s5_wc_mat: null
s5_updated: "2026-12-08"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 8c4789bad93559ea16357fa26de72f9e3481901a1a2a864a1d240baf82c1cd26
---

# Cognex Corporation (CGNX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 16.09 / 58.05 |
| Market Cap | $8.42B (Sweet Spot $2B-$80B: Yes) |
| Price | 49.99 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.629 / 0.491 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4210 / 0.5971 / 0.705 |
| Primary 0.45d Spread / OI / DTE | 83.87% / 23 / 38 |
| 25d Skew Norm / 5d Delta | 0.1511 / 0.0845 |
| 25d Call Wing (Spread / OI) | 40.00% / 230.0 |
| 25d Put Wing (Spread / OI) | 53.97% / 83.0 |
| Risk Note |  | convexity_gate: spread 83.9%; OI 23 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (1.15%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 5466 chars / No |
| Primary Risk | No material bull traps found. Strong balance sheet, no customer concentration, no inventory stall, no dilution or non-binding LOIs. |
| Tribunal Summary | Clean CALL setup. Fortress balance sheet (AltmanZ 10.5) and strong fundamentals (Piotroski 7/9) support thesis. No customer concentration, inventory stall, or dilution risks identified in the 10-K excerpt. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ZBRA]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.64 | 36.26% | 2.26 | 0.7193 | 6.94% | 0.3315 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $69.80 was 42% above CGNX's recorded price of $48.86 (20 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on CGNX surged to 153% of volume, well above its 20-day avg of 19%
- **[medium] `price_sentiment_divergence`:** CGNX price down 2.3% with significantly lower volume (0 vs 2.00M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
