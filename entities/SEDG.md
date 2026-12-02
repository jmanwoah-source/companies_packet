---
ticker: SEDG
name: "SolarEdge Technologies, Inc."
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -77.95
quant_composite_score: 11.02
market_cap: 1300202400.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 17.6
s5_sv_pct: 54.56
s5_dtc: 3.52
s5_pc_vol: 0.752
s5_em_5d_pct: 11.48
s5_div: 0.282
s5_wc_mat: 0.722
s5_updated: "2026-12-02"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/watchlist
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
wiki_state_hash: 48e90b2f78a49a991f10b49cae8f1166a5de1439f31d0c3fd1c0062c919cdcd7
---

# SolarEdge Technologies, Inc. (SEDG)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -77.95 / 11.02 |
| Market Cap | $1.30B (Sweet Spot $2B-$80B: No) |
| Price | 21.00 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.075 / 0.963 |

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

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.16%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Customer Concentration | 35.8% |
| Primary Risk | No bear traps. Deep distress (AltmanZ 0.39), massive loss reduction but still negative, gross profit turnaround insufficient to offset net loss. Demand slowdown confirms fragility. |
| Tribunal Summary | PUT thesis strongly supported by AltmanZ 0.39 distress and net losses. While gross profit improved to 16.6%, the company remains unprofitable with a $405M net loss. Demand slowdown is explicitly cited. No fortress balance sheet or short-squeeze catalysts detected. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ENPH]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 17.6 | 54.56% | 3.52 | 0.7524 | 11.48% | 0.2822 | 0.722 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $29.89 sits 35% above current price $22.07 for SEDG (18 analysts)
- **[medium] `short_interest_spike`:** Short interest in SEDG rose 21% to 12.51M shares (20.6% of float, ~3.5 days to cover)
- **[medium] `sentiment_price_divergence`:** SEDG sentiment reads bearish (-0.33) while the share price rose 4.9% on Dec 1

### SEC Item 1A Risk Diff (10-Q 2026-11-05, mat=0.722)
- [MODIFIED] In addition to the other information set forth in this report, you should carefully consider the risks set forth below and the risk factors as described in Part I, Item 1A, “Risk Factors”, in our Annu
- [MODIFIED] In particular, following the U.S. Supreme Court’s ruling, the U.S. Administration imposed a temporary 10% import surcharge under Section 122 of the Trade Act of 1974 (“Section 122”) on substantially a
<!-- STAGE5_END -->
