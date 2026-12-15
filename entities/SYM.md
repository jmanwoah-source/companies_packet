---
ticker: SYM
name: "Symbotic Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 77.51
quant_composite_score: 88.76
market_cap: 19191377923.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 8.41
s5_sv_pct: 42.75
s5_dtc: 6.14
s5_pc_vol: 1.196
s5_em_5d_pct: 8.87
s5_div: 0.321
s5_wc_mat: 0.619
s5_updated: "2026-12-15"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
wiki_state_hash: 1b91d2c03ccf0d41e89baeba1949f9b4f9def6295a24d839902fbebbc11c8676
---

# Symbotic Inc. (SYM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 77.51 / 88.76 |
| Market Cap | $19.19B (Sweet Spot $2B-$80B: Yes) |
| Price | 31.48 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.989 / 0.111 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6632 / 0.7963 / 0.833 |
| Primary 0.45d Spread / OI / DTE | 53.33% / 171 / 31 |
| 25d Skew Norm / 5d Delta | 0.2349 / 0.2657 |
| 25d Call Wing (Spread / OI) | 140.00% / 161.0 |
| 25d Put Wing (Spread / OI) | 42.42% / 614.0 |
| Risk Note |  | convexity_gate: spread 53.3% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 50, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.41 | 42.75% | 6.14 | 1.1957 | 8.87% | 0.3208 | 0.619 |

### PRO Anomalies
- **[medium] `insider_whale_buy`:** Stephen G Pagliuca reported a new SYM position through a $2,167,540 purchase (2026-12-11; filed 2026-12-14).
- **[medium] `analyst_target_divergence`:** Analyst mean target $56.15 was 82% above SYM's recorded price of $30.73 (16 analysts)
- **[medium] `price_sentiment_divergence`:** SYM price down 2.4% with significantly lower volume (0 vs 3.08M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-K 2026-11-23, mat=0.619)
- [MODIFIED] •We have achieved profitability, but we have not always been profitable in the past and we may not be able to sustain or increase our profitability in the future.
- [MODIFIED] •We depend heavily on our largest customer, and therefore, our success is heavily dependent on its ability to grow its business and its adoption of our systems.
<!-- STAGE5_END -->
