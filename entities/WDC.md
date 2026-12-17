---
ticker: WDC
name: "Western Digital Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 67.93
quant_composite_score: 83.97
market_cap: 113753016470.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 32.2
s5_sv_pct: 47.97
s5_dtc: 1.56
s5_pc_vol: 0.787
s5_em_5d_pct: 10.1
s5_div: -0.018
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: aad5ce22c9c7de55a33b442f14819b1f6ae02b8f12bacf7aa81908cac713eb38
---

# Western Digital Corporation (WDC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 67.93 / 83.97 |
| Market Cap | $113.75B (Sweet Spot $2B-$80B: No) |
| Price | 303.89 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.834 / 0.130 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7167 / 1.0423 / 0.688 |
| Primary 0.45d Spread / OI / DTE | 39.71% / 0 / 43 |
| 25d Skew Norm / 5d Delta | 0.0700 / -0.0583 |
| 25d Call Wing (Spread / OI) | 18.93% / 1.0 |
| 25d Put Wing (Spread / OI) | 64.97% / 6.0 |
| Risk Note |  | convexity_gate: spread 39.7%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 15107 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 18.67), strong margin expansion, clear HAMR catalyst, no dilution/churn risks identified in transcript. |
| Tribunal Summary | Bull trap risk is low. Strong execution, expanding margins, and clear AI/HAMR catalyst support CALL thesis. Thin short wing and low liquidity are structural risks but not fundamental killers. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[SNDK]], [[STX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 32.2 | 47.97% | 1.56 | 0.7869 | 10.1% | -0.0179 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $569.50 was 63% above WDC's recorded price of $347.80 (24 analysts)
- **[medium] `price_sentiment_divergence`:** WDC price up 11.1% with significantly lower volume (0 vs 6.19M average, 0.0x), weak move that may not be sustainable
- **[medium] `youtube_mention_spike`:** YouTube mentions of WDC jumped to 4 in the last day, about 5.2x their recent average of 0.8 per day.

### Active Narratives
- Micron, Sandisk and Western Digital Slide About 7% as Election and Memory-Demand Worries Hit Storage Stocks *(sent=-0.4230769230769231)*
<!-- STAGE5_END -->
