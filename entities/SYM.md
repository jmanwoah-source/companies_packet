---
ticker: SYM
name: "Symbotic Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 85.43
quant_composite_score: 92.71
market_cap: 19191377923.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 18.51
s5_sv_pct: 50.97
s5_dtc: 6.14
s5_pc_vol: 0.303
s5_em_5d_pct: 9.07
s5_div: 0.13
s5_wc_mat: 0.619
s5_updated: "2026-12-16"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
- signal/filing_risk
wiki_state_hash: 1bc5dabbcb45da5396004b7075abe552b8d2efc2123d4db5e2b9c96dee9470ad
---

# Symbotic Inc. (SYM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 85.43 / 92.71 |
| Market Cap | $19.19B (Sweet Spot $2B-$80B: Yes) |
| Price | 31.48 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.140 / 0.059 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6554 / 0.8108 / 0.808 |
| Primary 0.45d Spread / OI / DTE | 64.94% / 191 / 30 |
| 25d Skew Norm / 5d Delta | 0.0555 / 0.0863 |
| 25d Call Wing (Spread / OI) | 109.09% / 226.0 |
| 25d Put Wing (Spread / OI) | 83.87% / 615.0 |
| Risk Note |  | convexity_gate: spread 64.9% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.31%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | FAIL / 77% / -12.0 |
| 10-K Corpus / Degraded | 8038 chars / No |
| Primary Risk | Backlog heavily concentrated in Walmart ($7B). Loss or delay of this single customer would devastate revenue and thesis. |
| Tribunal Summary | Bull trap risk stems from extreme customer concentration. Walmart represents ~31% of total backlog. A churn or delay in this single relationship creates severe downside risk for a long call setup. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 18.51 | 50.97% | 6.14 | 0.3027 | 9.07% | 0.1299 | 0.619 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $56.15 was 75% above SYM's recorded price of $31.94 (16 analysts)
- **[medium] `price_sentiment_divergence`:** SYM price up 3.9% with significantly lower volume (0 vs 3.02M average, 0.0x), weak move that may not be sustainable
- **[medium] `insider_whale_buy`:** Stephen G Pagliuca reported a new SYM position through a $2,167,540 purchase (2026-12-11; filed 2026-12-14).

### SEC Item 1A Risk Diff (10-K 2026-11-23, mat=0.619)
- [MODIFIED] •We have achieved profitability, but we have not always been profitable in the past and we may not be able to sustain or increase our profitability in the future.
- [MODIFIED] •We depend heavily on our largest customer, and therefore, our success is heavily dependent on its ability to grow its business and its adoption of our systems.
<!-- STAGE5_END -->
