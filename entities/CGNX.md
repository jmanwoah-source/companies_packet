---
ticker: CGNX
name: "Cognex Corporation"
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 32.21
quant_composite_score: 66.1
market_cap: 7873355280.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -36.68
s5_sv_pct: 35.97
s5_dtc: 3.15
s5_pc_vol: 0.236
s5_em_5d_pct: 7.08
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-11"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/retail_crowded
wiki_state_hash: 1c048ec1e14969446d2ca056ba8a1d5eb1a003b5a96757e0769de0c7e2196f00
---

# Cognex Corporation (CGNX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 32.21 / 66.10 |
| Market Cap | $7.87B (Sweet Spot $2B-$80B: Yes) |
| Price | 46.76 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.600 / 0.316 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 60, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.09%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 5466 chars / No |
| Primary Risk | No material bull traps found. Strong balance sheet, no customer concentration, no inventory stall, no dilution or non-binding LOIs. |
| Tribunal Summary | Clean CALL setup. Fortress balance sheet (AltmanZ 10.5) and strong fundamentals (Piotroski 7/9) support thesis. No customer concentration, inventory stall, or dilution risks identified in the 10-K excerpt. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ZBRA]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -36.68 | 35.97% | 3.15 | 0.2364 | 7.08% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $69.80 was 50% above CGNX's recorded price of $46.32 (20 analysts)
- **[medium] `price_sentiment_divergence`:** CGNX price down 5.1% with lower than average volume (1.54M vs 2.01M average, 0.8x), weak move that may not be sustainable
- **[high] `short_volume_ratio_spike`:** Short selling pressure on CGNX surged to 222% of volume, well above its 20-day avg of 19%
<!-- STAGE5_END -->
