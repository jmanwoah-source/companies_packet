---
ticker: NTAP
name: "NetApp, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -14.13
quant_composite_score: 42.93
market_cap: 33915668730.0
execution_sweet_spot: true
options_gate: "NOTE_EARNINGS"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.45
s5_sv_pct: 61.84
s5_dtc: 4.68
s5_pc_vol: 0.104
s5_em_5d_pct: 10.65
s5_div: 0.054
s5_wc_mat: 0.854
s5_updated: "2026-11-29"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_earnings
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 04b37f9407d0fc2189ea179e066b9599a1aef0fd35b5dc1416e3bbdc65ca1d6d
---

# NetApp, Inc. (NTAP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -14.13 / 42.93 |
| Market Cap | $33.92B (Sweet Spot $2B-$80B: Yes) |
| Price | 172.67 |
| Options Gate / Structure | NOTE_EARNINGS / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.513 / 0.634 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6251 / 0.7460 / 0.838 |
| Primary 0.45d Spread / OI / DTE | 30.70% / 455 / 46 |
| 25d Skew Norm / 5d Delta | 0.0928 / N/A |
| 25d Call Wing (Spread / OI) | 69.66% / 593.0 |
| 25d Put Wing (Spread / OI) | 58.46% / 88.0 |
| Risk Note |  | convexity_gate: spread 30.7% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: 1, tag: EARNINGS_BINARY_AVOID)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-01T06:13Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 45% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Customer Concentration | 10.0% |
| Primary Risk | Supply chain constraints and inflationary pressures on memory components are eroding gross margins and threatening the ability to meet customer demand, creating a structural headwind to revenue growth and profitability. |
| Tribunal Summary | NetApp is facing a direct margin squeeze from rising memory and component costs, which management admits has already impacted gross margins and is expected to persist. While the company has raised prices, the lag in customer acceptance and the tight supply environment for specific products create a risk of lost revenue if demand cannot be met. The lack of disclosed customer concentration suggests a diversified base, but the operational friction from supply chain issues poses a significant threat to the execution of the long thesis. The negative share count growth is a positive signal, but it d |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DELL]], [[NTNX]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.45 | 61.84% | 4.68 | 0.1037 | 10.65% | 0.0542 | 0.854 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[DELL]]

### PRO Anomalies
- **[medium] `options_skew_extreme`:** NTAP 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** NTAP price up 4.6% with significantly lower volume (845.07K vs 1.77M average, 0.5x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** NTAP shows unusual volume drop: 845.07K vs 1.77M average (0.5x normal), indicating decreased interest or consolidation phase

### SEC Item 1A Risk Diff (10-Q 2026-09-02, mat=0.854)
- [MODIFIED] Item 1A. Risk Factors. Our future business, operations and financial results are subject to various risks and uncertainties, including those described in Part I, Item 1A, “Risk Factors” in our 2026 An
<!-- STAGE5_END -->
