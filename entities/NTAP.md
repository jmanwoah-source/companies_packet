---
ticker: NTAP
name: "NetApp, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -9.12
quant_composite_score: 45.44
market_cap: 33915668730.0
execution_sweet_spot: true
options_gate: "NOTE_EARNINGS"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 7.51
s5_sv_pct: 68.13
s5_dtc: 4.68
s5_pc_vol: 0.559
s5_em_5d_pct: 10.93
s5_div: -0.01
s5_wc_mat: 0.854
s5_updated: "2026-12-01"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_earnings
- liquidity/thin_risk
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 9fa5ef0527cd5012d43500267763596c784277355d3946dda45f75dbe58d3a73
---

# NetApp, Inc. (NTAP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -9.12 / 45.44 |
| Market Cap | $33.92B (Sweet Spot $2B-$80B: Yes) |
| Price | 172.67 |
| Options Gate / Structure | NOTE_EARNINGS / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.556 / 0.634 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5698 / 0.7214 / 0.790 |
| Primary 0.45d Spread / OI / DTE | 12.35% / 516 / 45 |
| 25d Skew Norm / 5d Delta | 0.0418 / N/A |
| 25d Call Wing (Spread / OI) | 26.26% / 459.0 |
| 25d Put Wing (Spread / OI) | 8.00% / 300.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: 0, tag: EARNINGS_BINARY_AVOID)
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
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[DELL]], [[NTNX]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 7.51 | 68.13% | 4.68 | 0.5595 | 10.93% | -0.0098 | 0.854 |

### PRO Anomalies
- **[medium] `options_iv_rank_spike`:** NTAP implied volatility is at an IV rank of 90 out of 100 for the past year (ATM IV 78%): the options market is pricing unusually large moves versus this stock's own history.
- **[medium] `volume_spike_anomaly`:** NTAP shows unusual volume spike: 3.86M vs 1.92M average (2.0x normal), indicating increased interest or potential news catalyst
- **[medium] `options_skew_extreme`:** NTAP 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.

### SEC Item 1A Risk Diff (10-Q 2026-09-02, mat=0.854)
- [MODIFIED] Item 1A. Risk Factors. Our future business, operations and financial results are subject to various risks and uncertainties, including those described in Part I, Item 1A, “Risk Factors” in our 2026 An
<!-- STAGE5_END -->
