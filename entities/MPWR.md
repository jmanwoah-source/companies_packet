---
ticker: MPWR
name: "Monolithic Power Systems, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -56.13
quant_composite_score: 21.94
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
s5_d30: -37.32
s5_sv_pct: 48.16
s5_dtc: 1.25
s5_pc_vol: 0.654
s5_em_5d_pct: 9.76
s5_div: 0.403
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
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
wiki_state_hash: 123b1e5924110b540af7f6f3bbe727a3f7843b12ecc8ddae0b17385b724116cd
---

# Monolithic Power Systems, Inc. (MPWR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -56.13 / 21.94 |
| Market Cap | $65.34B (Sweet Spot $2B-$80B: Yes) |
| Price | 1339.74 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.271 / 0.811 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6685 / 1.2303 / 0.543 |
| Primary 0.45d Spread / OI / DTE | 14.20% / 7 / 38 |
| 25d Skew Norm / 5d Delta | 0.1186 / N/A |
| 25d Call Wing (Spread / OI) | 36.23% / 19.0 |
| 25d Put Wing (Spread / OI) | 24.08% / 26.0 |
| Risk Note |  | convexity_gate: OI 7 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 58, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ON]], [[POWI]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -37.32 | 48.16% | 1.25 | 0.6545 | 9.76% | 0.4028 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $1831.36 was 40% above MPWR's recorded price of $1307.28 (14 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on MPWR surged to 131% of volume, well above its 20-day avg of 12%
- **[medium] `options_skew_extreme`:** MPWR 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
