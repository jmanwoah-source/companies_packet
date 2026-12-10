---
ticker: MPWR
name: "Monolithic Power Systems, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -55.02
quant_composite_score: 22.49
market_cap: 65336440320.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -30.7
s5_sv_pct: 48.49
s5_dtc: 1.53
s5_pc_vol: 0.698
s5_em_5d_pct: 9.35
s5_div: 0.339
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
tags:
- pillar/semi_subsystems
- etf/smh
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: d35a62af64379b89195df466fb902ba9de68e016ddefc96fc241dd4d0714fc5c
---

# Monolithic Power Systems, Inc. (MPWR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -55.02 / 22.49 |
| Market Cap | $65.34B (Sweet Spot $2B-$80B: Yes) |
| Price | 1339.74 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.272 / 0.797 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6973 / 1.1053 / 0.631 |
| Primary 0.45d Spread / OI / DTE | 15.71% / 28 / 36 |
| 25d Skew Norm / 5d Delta | 0.0739 / N/A |
| 25d Call Wing (Spread / OI) | 32.00% / 19.0 |
| 25d Put Wing (Spread / OI) | 31.77% / 26.0 |
| Risk Note |  | convexity_gate: OI 28 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (3.43%), SMH (1.67%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-07T13:34Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 65% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Primary Risk | The restatement of FY2024 and Q1-Q3 2025 financial statements due to a material weakness in internal controls over deferred tax accounting creates a structural governance and regulatory risk that undermines the reliability of the long thesis, independent of the strong Altman Z score (11.83). |
| Tribunal Summary | While the balance sheet is fortress-like with an Altman Z of 11.83 and minimal debt, the company has admitted to a material weakness in internal controls, necessitating a restatement of the prior year and three quarters of the current year. This restatement, driven by an error in accounting for foreign tax incentives, introduces significant legal, regulatory, and reputational risk that could depress valuation multiples. The risk factors highlight heavy dependence on Asia and China, exposing the company to geopolitical and supply chain shocks that are outside its control. Although margins are i |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ON]], [[POWI]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -30.7 | 48.49% | 1.53 | 0.6984 | 9.35% | 0.3389 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $1831.36 was 34% above MPWR's recorded price of $1357.80 (14 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on MPWR surged to 77% of volume, well above its 20-day avg of 12%
- **[medium] `options_skew_extreme`:** MPWR 25-delta skew steepened to the 99th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
