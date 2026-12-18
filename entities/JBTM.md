---
ticker: JBTM
name: "JBT Marel Corporation"
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 23.76
quant_composite_score: 61.88
market_cap: 6291775722.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 92.18
s5_dtc: 11.33
s5_pc_vol: null
s5_em_5d_pct: 4.13
s5_div: 0.467
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 7afb0e2f8cf66ea9ca1cd10b7300fc004df66f1bb08f355fd626a494809c92a4
---

# JBT Marel Corporation (JBTM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 23.76 / 61.88 |
| Market Cap | $6.29B (Sweet Spot $2B-$80B: Yes) |
| Price | 123.18 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.441 / 0.235 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2788 / 0.2244 / 1.242 |
| Primary 0.45d Spread / OI / DTE | 87.02% / 2 / 28 |
| 25d Skew Norm / 5d Delta | 0.2299 / 0.0875 |
| 25d Call Wing (Spread / OI) | 195.29% / 202.0 |
| 25d Put Wing (Spread / OI) | 195.18% / 0.0 |
| Risk Note |  | convexity_gate: spread 87.0%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (1.71%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 13146 chars / No |
| Primary Risk | CPG revenue decline and supply chain synergy delays due to tariffs/logistics distract from core Protein growth. Thin short wing increases theta risk. |
| Tribunal Summary | Thesis relies on 2028 margin target, but near-term CPG weakness and tariff-driven supply chain distractions create execution risk. Low liquidity and thin short wing amplify downside if guidance slips. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 92.18% | 11.33 | None | 4.13% | 0.4667 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $160.13 was 25% above JBTM's recorded price of $127.63 (8 analysts)
- **[medium] `price_sentiment_divergence`:** JBTM price up 2.2% with significantly lower volume (0 vs 428.18K average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** JBTM sentiment reads bullish (0.50) while the share price fell 1.7% on Dec 10

### Active Narratives
- Several Companies Experience Changes in Benchmark Index Membership *(sent=-0.01818181818181818)*
<!-- STAGE5_END -->
