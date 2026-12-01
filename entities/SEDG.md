---
ticker: SEDG
name: "SolarEdge Technologies, Inc."
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -76.24
quant_composite_score: 11.88
market_cap: 1300202400.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 8.03
s5_sv_pct: 64.48
s5_dtc: 3.52
s5_pc_vol: 0.228
s5_em_5d_pct: 12.03
s5_div: 0.068
s5_wc_mat: 0.722
s5_updated: "2026-11-29"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/watchlist
- gate/note_low_liq
- signal/filing_risk
wiki_state_hash: a48244467adaba4797f033b7d8e67fe82e487a20b9047dbbeb7306315b082584
---

# SolarEdge Technologies, Inc. (SEDG)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -76.24 / 11.88 |
| Market Cap | $1.30B (Sweet Spot $2B-$80B: No) |
| Price | 21.00 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.111 / 0.963 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8648 / 0.8805 / 0.982 |
| Primary 0.45d Spread / OI / DTE | 44.78% / 661 / 46 |
| 25d Skew Norm / 5d Delta | -0.0235 / N/A |
| 25d Call Wing (Spread / OI) | 45.00% / 457.0 |
| 25d Put Wing (Spread / OI) | 81.72% / 628.0 |
| Risk Note |  | convexity_gate: spread 44.8% |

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
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ENPH]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.03 | 64.48% | 3.52 | 0.2282 | 12.03% | 0.0681 | 0.722 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $29.89 sits 42% above current price $21.00 for SEDG (18 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on SEDG surged to 28% of volume, well above its 20-day avg of 19%
- **[medium] `short_interest_spike`:** Short interest in SEDG rose 21% to 12.51M shares (20.6% of float, ~3.5 days to cover)

### SEC Item 1A Risk Diff (10-Q 2026-11-05, mat=0.722)
- [MODIFIED] In addition to the other information set forth in this report, you should carefully consider the risks set forth below and the risk factors as described in Part I, Item 1A, “Risk Factors”, in our Annu
- [MODIFIED] In particular, following the U.S. Supreme Court’s ruling, the U.S. Administration imposed a temporary 10% import surcharge under Section 122 of the Trade Act of 1974 (“Section 122”) on substantially a
<!-- STAGE5_END -->
