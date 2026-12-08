---
ticker: WDC
name: "Western Digital Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 68.33
quant_composite_score: 84.16
market_cap: 118151311720.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -35.66
s5_sv_pct: 45.88
s5_dtc: 2.25
s5_pc_vol: 1.019
s5_em_5d_pct: 11.2
s5_div: 0.108
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: f7cb0000bfff072d099e33b23ec9a5d3358f9f6fd1e3cb18b3ca48efc5306ef1
---

# Western Digital Corporation (WDC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 68.33 / 84.16 |
| Market Cap | $118.15B (Sweet Spot $2B-$80B: No) |
| Price | 315.64 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.838 / 0.128 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7604 / 1.0574 / 0.719 |
| Primary 0.45d Spread / OI / DTE | 34.37% / 524 / 38 |
| 25d Skew Norm / 5d Delta | 0.0654 / -0.0022 |
| 25d Call Wing (Spread / OI) | 23.76% / 1173.0 |
| 25d Put Wing (Spread / OI) | 60.50% / 1059.0 |
| Risk Note |  | convexity_gate: spread 34.4% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 58, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[SNDK]], [[STX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -35.66 | 45.88% | 2.25 | 1.0187 | 11.2% | 0.1078 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $569.50 was 90% above WDC's recorded price of $298.83 (24 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on WDC surged to 115% of volume, well above its 20-day avg of 16%
- **[medium] `price_sentiment_divergence`:** WDC price down 5.3% with lower than average volume (4.07M vs 7.02M average, 0.6x), weak move that may not be sustainable

### Active Narratives
- Micron, Sandisk and Western Digital Slide About 7% as Election and Memory-Demand Worries Hit Storage Stocks *(sent=-0.4230769230769231)*
<!-- STAGE5_END -->
