---
ticker: NTAP
name: "NetApp, Inc."
pillar: AI_INFRA
tier: EMERGING_EDGE
net_score: 39.42
quant_composite_score: 69.71
market_cap: 33699032777.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.93
s5_sv_pct: 67.46
s5_dtc: 4.68
s5_pc_vol: 0.434
s5_em_5d_pct: 6.81
s5_div: 0.086
s5_wc_mat: 0.854
s5_updated: "2026-12-04"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_convexity
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 253850aa8bb37b9345b2914f6ee8168e4ed410ae75c03fbc4ca5c259ab7cc5fd
---

# NetApp, Inc. (NTAP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 39.42 / 69.71 |
| Market Cap | $33.70B (Sweet Spot $2B-$80B: Yes) |
| Price | 172.42 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.770 / 0.416 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: -4, tag: POST_EARNINGS_DRIFT)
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
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DELL]], [[NTNX]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.93 | 67.46% | 4.68 | 0.4344 | 6.81% | 0.0859 | 0.854 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[DELL]], [[NTNX]]

### PRO Anomalies
- **[medium] `mentions_3std_deviation`:** NTAP Mentions is significantly above, 3.7 standard deviations above baseline (current: 68.00, baseline: 13.45)
- **[medium] `mention_anomaly`:** NTAP experiencing significant mention volume spike: 68 mentions (3.0σ above its recent baseline)
- **[medium] `mentions_3std_deviation`:** NTAP Mentions is significantly above, 3.7 standard deviations above baseline (current: 67.00, baseline: 13.41)

### SEC Item 1A Risk Diff (10-Q 2026-09-02, mat=0.854)
- [MODIFIED] Item 1A. Risk Factors. Our future business, operations and financial results are subject to various risks and uncertainties, including those described in Part I, Item 1A, “Risk Factors” in our 2026 An
<!-- STAGE5_END -->
