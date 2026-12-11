---
ticker: MPWR
name: "Monolithic Power Systems, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -48.5
quant_composite_score: 25.75
market_cap: 65336440320.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 39.94
s5_sv_pct: 51.57
s5_dtc: 1.53
s5_pc_vol: 0.395
s5_em_5d_pct: 9.9
s5_div: 0.17
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/semi_subsystems
- etf/smh
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: d9d98e70e57cea1554fdafbd6193339f80c9e766c8f40a7e635684a78dcfc14f
---

# Monolithic Power Systems, Inc. (MPWR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -48.50 / 25.75 |
| Market Cap | $65.34B (Sweet Spot $2B-$80B: Yes) |
| Price | 1339.74 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.314 / 0.764 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6603 / 1.0715 / 0.616 |
| Primary 0.45d Spread / OI / DTE | 17.56% / 2 / 35 |
| 25d Skew Norm / 5d Delta | 0.1196 / N/A |
| 25d Call Wing (Spread / OI) | 35.94% / 63.0 |
| 25d Put Wing (Spread / OI) | 25.12% / 12.0 |
| Risk Note |  | convexity_gate: OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 55, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ON]], [[POWI]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 39.94 | 51.57% | 1.53 | 0.3949 | 9.9% | 0.17 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $1831.36 was 42% above MPWR's recorded price of $1289.46 (14 analysts)
- **[medium] `sentiment_price_divergence`:** MPWR sentiment reads bullish (0.43) while the share price fell 5.0% on Dec 10
- **[medium] `price_sentiment_divergence`:** MPWR price down 5.0% with significantly lower volume (0 vs 885.36K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
