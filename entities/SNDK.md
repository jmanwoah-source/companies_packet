---
ticker: SNDK
name: "Sandisk Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 77.51
quant_composite_score: 88.76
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
s5_d30: 13.78
s5_sv_pct: 36.09
s5_dtc: 1.0
s5_pc_vol: 0.627
s5_em_5d_pct: 13.81
s5_div: 0.234
s5_wc_mat: null
s5_updated: "2026-12-17"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 626292c4cf5e0022fc8ddaf4a8ac316e018b6524ca0419aaa16b90a98192d291
---

# Sandisk Corporation (SNDK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 77.51 / 88.76 |
| Market Cap | $97.43B (Sweet Spot $2B-$80B: No) |
| Price | 85.59 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.878 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9157 / 1.3641 / 0.671 |
| Primary 0.45d Spread / OI / DTE | 10.06% / 136 / 43 |
| 25d Skew Norm / 5d Delta | 0.0609 / 0.0001 |
| 25d Call Wing (Spread / OI) | 15.38% / 112.0 |
| 25d Put Wing (Spread / OI) | 8.16% / 116.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-16 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 10% / +5.0 |
| 10-K Corpus / Degraded | 9073 chars / No |
| Primary Risk | No bull trap evidence found. Strong AI demand signals, fortress balance sheet, and no dilution/churn risks identified in transcript or 10-K. |
| Tribunal Summary | Transcript highlights strong AI-driven demand and 85.1% gross margin. No dilution, churn, or inventory stalls detected. AltmanZ 12.99 confirms financial strength. No red flags for call setup. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[STX]], [[WDC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 13.78 | 36.09% | 1.0 | 0.6266 | 13.81% | 0.2344 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[WDC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $233.28 was 153% above SNDK's recorded price of $92.01 (24 analysts)
- **[medium] `price_sentiment_divergence`:** SNDK price up 11.9% with significantly lower volume (0 vs 116.60M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** SNDK price down 4.6% with lower than average volume (93.93M vs 117.67M average, 0.8x), weak move that may not be sustainable

### Active Narratives
- Micron Shifts NAND Production From Mobile Phones to Data-Center SSDs *(sent=-0.07142857142857142)*
- Goldman Sachs Upgrades Micron to Buy From Neutral While Trimming Target to $1,100 *(sent=0.3125)*
<!-- STAGE5_END -->
