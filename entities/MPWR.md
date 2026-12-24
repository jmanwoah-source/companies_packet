---
ticker: MPWR
name: "Monolithic Power Systems, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -56.89
quant_composite_score: 21.55
market_cap: 74989090560.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 43.75
s5_sv_pct: 56.12
s5_dtc: 1.53
s5_pc_vol: 1.816
s5_em_5d_pct: 7.84
s5_div: 0.188
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/semi_subsystems
- etf/smh
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 10e3e607a18db4e81394cb209b4d7fa1401b2676aa5c68f1de52341bdf397097
---

# Monolithic Power Systems, Inc. (MPWR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -56.89 / 21.55 |
| Market Cap | $74.99B (Sweet Spot $2B-$80B: Yes) |
| Price | 1537.67 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.303 / 0.852 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6137 / 0.8696 / 0.706 |
| Primary 0.45d Spread / OI / DTE | 9.19% / 27 / 57 |
| 25d Skew Norm / 5d Delta | 0.1049 / 0.0192 |
| 25d Call Wing (Spread / OI) | 36.36% / 8.0 |
| 25d Put Wing (Spread / OI) | 19.79% / 7.0 |
| Risk Note |  | convexity_gate: OI 27 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (3.56%), SMH (1.77%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-07T13:34Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 65% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Primary Risk | The restatement of FY2024 and Q1-Q3 2025 financial statements due to a material weakness in internal controls over deferred tax accounting creates a structural governance and regulatory risk that undermines the reliability of the long thesis, independent of the strong Altman Z score (11.83). |
| Tribunal Summary | While the balance sheet is fortress-like with an Altman Z of 11.83 and minimal debt, the company has admitted to a material weakness in internal controls, necessitating a restatement of the prior year and three quarters of the current year. This restatement, driven by an error in accounting for foreign tax incentives, introduces significant legal, regulatory, and reputational risk that could depress valuation multiples. The risk factors highlight heavy dependence on Asia and China, exposing the company to geopolitical and supply chain shocks that are outside its control. Although margins are i |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ON]], [[POWI]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 43.75 | 56.12% | 1.53 | 1.8158 | 7.84% | 0.1883 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $1831.36 was 26% above MPWR's recorded price of $1449.62 (14 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on MPWR surged to 20% of volume, well above its 20-day avg of 13%
- **[medium] `price_sentiment_divergence`:** MPWR price up 2.2% with lower than average volume (492.13K vs 838.83K average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
