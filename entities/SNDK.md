---
ticker: SNDK
name: "Sandisk Corporation"
pillar: AI_INFRA
tier: GOLDEN
net_score: 87.2
quant_composite_score: 93.6
market_cap: 97428380850.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 15.63
s5_sv_pct: 41.44
s5_dtc: 1.0
s5_pc_vol: 0.905
s5_em_5d_pct: 14.36
s5_div: 0.09
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/golden
- gate/approved
- liquidity/normal
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 673c1a0bfb110ae5123add7640c2c6dbaa856fedb891964fede8d11c30f7706e
---

# Sandisk Corporation (SNDK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 87.20 / 93.60 |
| Market Cap | $97.43B (Sweet Spot $2B-$80B: No) |
| Price | 85.59 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 1.140 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0260 / 1.3181 / 0.778 |
| Primary 0.45d Spread / OI / DTE | 10.96% / 22245 / 31 |
| 25d Skew Norm / 5d Delta | 0.0937 / -0.0085 |
| 25d Call Wing (Spread / OI) | 3.39% / 685.0 |
| 25d Put Wing (Spread / OI) | 4.65% / 18343.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 51, tag: CLEAN_WINDOW)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-15 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 10% / +5.0 |
| 10-K Corpus / Degraded | 9077 chars / No |
| Primary Risk | No material red flags found. Strong execution, fortress balance sheet, and positive guidance override minor short-volume noise. |
| Tribunal Summary | Transcript shows strong execution, margin expansion, and buybacks. No dilution, churn, or WIP issues. Short volume spike is manageable against fortress balance sheet and raised guidance. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[STX]], [[WDC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 15.63 | 41.44% | 1.0 | 0.9052 | 14.36% | 0.0902 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[WDC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $233.28 was 170% above SNDK's recorded price of $86.20 (24 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on SNDK surged to 30% of volume, well above its 20-day avg of 16%
- **[medium] `price_sentiment_divergence`:** SNDK price down 8.6% with lower than average volume (95.88M vs 121.11M average, 0.8x), weak move that may not be sustainable

### Active Narratives
- Micron Shifts NAND Production From Mobile Phones to Data-Center SSDs *(sent=-0.07142857142857142)*
- US Stock Futures Rise as Tech Extends Rebound; Tesla and SpaceX in Focus on Merger Report *(sent=0.8)*
<!-- STAGE5_END -->
