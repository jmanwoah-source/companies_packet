---
ticker: MPWR
name: "Monolithic Power Systems, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -51.38
quant_composite_score: 24.31
market_cap: 69995247360.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -28.72
s5_sv_pct: 57.34
s5_dtc: 2.7
s5_pc_vol: 3.062
s5_em_5d_pct: 7.97
s5_div: 0.002
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/semi_subsystems
- etf/smh
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 779df8f7f27c6fef67f7ecae82e6287f88ef0f24d945272dbcf3af6b629d71af
---

# Monolithic Power Systems, Inc. (MPWR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -51.38 / 24.31 |
| Market Cap | $70.00B (Sweet Spot $2B-$80B: Yes) |
| Price | 1435.27 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.359 / 0.842 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6482 / 0.8471 / 0.765 |
| Primary 0.45d Spread / OI / DTE | 11.92% / 43 / 51 |
| 25d Skew Norm / 5d Delta | 0.0720 / -0.0329 |
| 25d Call Wing (Spread / OI) | 22.86% / 49.0 |
| 25d Put Wing (Spread / OI) | 22.66% / 5.0 |
| Risk Note |  | convexity_gate: OI 43 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 36, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.68%), SMH (1.66%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-07T13:34Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 65% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Primary Risk | The restatement of FY2024 and Q1-Q3 2025 financial statements due to a material weakness in internal controls over deferred tax accounting creates a structural governance and regulatory risk that undermines the reliability of the long thesis, independent of the strong Altman Z score (11.83). |
| Tribunal Summary | While the balance sheet is fortress-like with an Altman Z of 11.83 and minimal debt, the company has admitted to a material weakness in internal controls, necessitating a restatement of the prior year and three quarters of the current year. This restatement, driven by an error in accounting for foreign tax incentives, introduces significant legal, regulatory, and reputational risk that could depress valuation multiples. The risk factors highlight heavy dependence on Asia and China, exposing the company to geopolitical and supply chain shocks that are outside its control. Although margins are i |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ON]], [[POWI]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -28.72 | 57.34% | 2.7 | 3.0623 | 7.97% | 0.0019 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $1831.36 was 28% above MPWR's recorded price of $1426.06 (14 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on MPWR surged to 23% of volume, well above its 20-day avg of 15%
- **[medium] `short_interest_spike`:** Short interest in MPWR rose 20% to 1.83M shares (3.9% of float, ~2.7 days to cover)
<!-- STAGE5_END -->
