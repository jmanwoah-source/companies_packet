---
ticker: OUST
name: "Ouster, Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: -84.29
quant_composite_score: 7.86
market_cap: 2032241185.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.01
s5_sv_pct: 39.49
s5_dtc: 2.82
s5_pc_vol: 0.333
s5_em_5d_pct: 12.78
s5_div: -0.24
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 1d4e49aa17fcc90f3b4719727297c3723ea16332a5da736c0719d3fff5e5aa73
---

# Ouster, Inc. (OUST)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -84.29 / 7.86 |
| Market Cap | $2.03B (Sweet Spot $2B-$80B: Yes) |
| Price | 27.84 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.100 / 1.146 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8930 / 1.2324 / 0.725 |
| Primary 0.45d Spread / OI / DTE | 39.02% / 937 / 30 |
| 25d Skew Norm / 5d Delta | 0.1628 / 0.1250 |
| 25d Call Wing (Spread / OI) | 42.42% / 1574.0 |
| 25d Put Wing (Spread / OI) | 74.07% / 71.0 |
| Risk Note |  | convexity_gate: spread 39.0% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (1.12%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | FAIL / 35% / -2.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | AltmanZ 12.13 indicates fortress balance sheet, providing liquidity cushion to survive losses and avoid immediate bankruptcy risk. |
| Tribunal Summary | Strong balance sheet (AltmanZ 12.13) mitigates distress risk. High cash reserves allow continued operation despite significant losses ($60M net loss, $973M deficit) and high R&D burn ($65M). No immediate solvency threat. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.01 | 39.49% | 2.82 | 0.3327 | 12.78% | -0.2397 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.83 was 99% above OUST's recorded price of $25.50 (6 analysts)
- **[medium] `price_sentiment_divergence`:** OUST price down 7.6% with significantly lower volume (0 vs 2.18M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** OUST sentiment reads bullish (0.07) while the share price fell 6.8% on Dec 10
<!-- STAGE5_END -->
