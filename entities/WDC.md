---
ticker: WDC
name: "Western Digital Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 64.52
quant_composite_score: 82.26
market_cap: 136665327300.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 8.86
s5_sv_pct: 63.9
s5_dtc: 1.56
s5_pc_vol: 1.05
s5_em_5d_pct: 8.32
s5_div: -0.023
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: d3926e75f0b1fd86f43fd703f95811ffebaf052e86a14d1e842d4f3cd129b538
---

# Western Digital Corporation (WDC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 64.52 / 82.26 |
| Market Cap | $136.67B (Sweet Spot $2B-$80B: No) |
| Price | 365.10 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.867 / 0.215 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6376 / 0.8244 / 0.773 |
| Primary 0.45d Spread / OI / DTE | 11.11% / 265 / 57 |
| 25d Skew Norm / 5d Delta | 0.0662 / 0.0758 |
| 25d Call Wing (Spread / OI) | 11.70% / 1417.0 |
| 25d Put Wing (Spread / OI) | 12.27% / 44.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 42, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[SNDK]], [[STX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.86 | 63.9% | 1.56 | 1.0495 | 8.32% | -0.0227 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SNDK]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $569.50 was 57% above WDC's recorded price of $362.62 (24 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on WDC surged to 37% of volume, well above its 20-day avg of 17%
- **[medium] `price_sentiment_divergence`:** WDC price up 3.2% with lower than average volume (4.53M vs 6.32M average, 0.7x), weak move that may not be sustainable

### Active Narratives
- Micron, Sandisk and Western Digital Slide About 7% as Election and Memory-Demand Worries Hit Storage Stocks *(sent=-0.4230769230769231)*
<!-- STAGE5_END -->
