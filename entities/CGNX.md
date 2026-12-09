---
ticker: CGNX
name: "Cognex Corporation"
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 35.57
quant_composite_score: 67.78
market_cap: 8417216220.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 9.1
s5_sv_pct: 36.99
s5_dtc: 2.26
s5_pc_vol: 0.086
s5_em_5d_pct: 6.46
s5_div: 0.317
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 914397f4f59213014605a07545ef537d2b1e425e291eb638453e39b52db91f4f
---

# Cognex Corporation (CGNX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 35.57 / 67.78 |
| Market Cap | $8.42B (Sweet Spot $2B-$80B: Yes) |
| Price | 49.99 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.633 / 0.316 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5194 / 0.5718 / 0.908 |
| Primary 0.45d Spread / OI / DTE | 83.64% / 24 / 37 |
| 25d Skew Norm / 5d Delta | -0.0697 / N/A |
| 25d Call Wing (Spread / OI) | 41.86% / 232.0 |
| 25d Put Wing (Spread / OI) | 140.43% / 83.0 |
| Risk Note |  | convexity_gate: spread 83.6%; OI 24 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ZBRA]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.1 | 36.99% | 2.26 | 0.0862 | 6.46% | 0.3167 | None |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** CGNX sentiment reads bullish (0.80) while the share price fell 1.5% on Dec 8
- **[medium] `analyst_target_divergence`:** Analyst mean target $69.80 was 42% above CGNX's recorded price of $49.09 (20 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on CGNX surged to 325% of volume, well above its 20-day avg of 19%
<!-- STAGE5_END -->
