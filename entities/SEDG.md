---
ticker: SEDG
name: "SolarEdge Technologies, Inc."
pillar: ENERGY_MATERIALS
tier: MIRAGE_SHORT
net_score: -81.63
quant_composite_score: 9.19
market_cap: 1300202400.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 11.13
s5_sv_pct: 57.62
s5_dtc: 3.52
s5_pc_vol: 0.618
s5_em_5d_pct: 11.13
s5_div: 0.156
s5_wc_mat: 0.722
s5_updated: "2026-12-03"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/mirage_short
- gate/note_low_liq
- signal/filing_risk
wiki_state_hash: ba79c033713d913523ea5eaeba2b1bb0e1e9766bd6e8f629384a88304efc4297
---

# SolarEdge Technologies, Inc. (SEDG)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -81.63 / 9.19 |
| Market Cap | $1.30B (Sweet Spot $2B-$80B: No) |
| Price | 21.00 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.133 / 1.107 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7730 / 0.9437 / 0.819 |
| Primary 0.45d Spread / OI / DTE | 52.92% / 0 / 50 |
| 25d Skew Norm / 5d Delta | -0.0025 / -0.0170 |
| 25d Call Wing (Spread / OI) | 70.21% / 0.0 |
| 25d Put Wing (Spread / OI) | 74.29% / 0.0 |
| Risk Note |  | convexity_gate: spread 52.9%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.16%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-03 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 14696 chars / No |
| Customer Concentration | 18.6% |
| Primary Risk | Extreme distress (Z=0.39), massive losses, inventory issues, and tariff headwinds confirm bearish thesis. No fortress balance sheet or rebound catalysts. |
| Tribunal Summary | Short squeeze risk exists (20.6% float, 3.5 days to cover) and sentiment divergence, but fundamental fragility (distress, losses, tariffs) overwhelmingly supports PUT thesis over 30-60 DTE. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ENPH]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 11.13 | 57.62% | 3.52 | 0.618 | 11.13% | 0.1556 | 0.722 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $29.17 sat 35% above SEDG's price of $21.52 when this signal was computed (18 analysts)
- **[medium] `short_interest_spike`:** Short interest in SEDG rose 21% to 12.51M shares (20.6% of float, ~3.5 days to cover)
- **[medium] `sentiment_price_divergence`:** SEDG sentiment reads bearish (-0.33) while the share price rose 4.9% on Dec 1

### SEC Item 1A Risk Diff (10-Q 2026-11-05, mat=0.722)
- [MODIFIED] In addition to the other information set forth in this report, you should carefully consider the risks set forth below and the risk factors as described in Part I, Item 1A, “Risk Factors”, in our Annu
- [MODIFIED] In particular, following the U.S. Supreme Court’s ruling, the U.S. Administration imposed a temporary 10% import surcharge under Section 122 of the Trade Act of 1974 (“Section 122”) on substantially a
<!-- STAGE5_END -->
