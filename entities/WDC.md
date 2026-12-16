---
ticker: WDC
name: "Western Digital Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 81.29
quant_composite_score: 90.64
market_cap: 113753016470.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -17.68
s5_sv_pct: 50.72
s5_dtc: 1.56
s5_pc_vol: 0.813
s5_em_5d_pct: 10.72
s5_div: -0.05
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: e73aa8ff2051da534a72a14287ad89759ec8eb03ee5a6bac5b9028204e558b53
---

# Western Digital Corporation (WDC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 81.29 / 90.64 |
| Market Cap | $113.75B (Sweet Spot $2B-$80B: No) |
| Price | 303.89 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 1.083 / 0.118 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7443 / 0.9805 / 0.759 |
| Primary 0.45d Spread / OI / DTE | 8.15% / 1058 / 30 |
| 25d Skew Norm / 5d Delta | 0.0755 / -0.0528 |
| 25d Call Wing (Spread / OI) | 7.28% / 3563.0 |
| 25d Put Wing (Spread / OI) | 12.32% / 787.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 50, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[SNDK]], [[STX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -17.68 | 50.72% | 1.56 | 0.8127 | 10.72% | -0.0503 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SNDK]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $569.50 was 81% above WDC's recorded price of $313.16 (24 analysts)
- **[medium] `youtube_mention_spike`:** YouTube mentions of WDC jumped to 4 in the last day, about 5.2x their recent average of 0.8 per day.
- **[medium] `options_skew_extreme`:** WDC 25-delta skew flattened to the 0th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.

### Active Narratives
- Micron, Sandisk and Western Digital Slide About 7% as Election and Memory-Demand Worries Hit Storage Stocks *(sent=-0.4230769230769231)*
<!-- STAGE5_END -->
