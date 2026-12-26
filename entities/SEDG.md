---
ticker: SEDG
name: "SolarEdge Technologies, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -65.52
quant_composite_score: 17.24
market_cap: 1274198352.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 28.79
s5_dtc: 5.89
s5_pc_vol: 0.839
s5_em_5d_pct: 9.76
s5_div: 0.067
s5_wc_mat: null
s5_updated: "2026-12-25"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/neutral
- gate/note_low_liq
wiki_state_hash: eba03e274ed15d7c9da2bba6c888805d9e6dda6cbe0ce6bd3465bd7bd6ae8422
---

# SolarEdge Technologies, Inc. (SEDG)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -65.52 / 17.24 |
| Market Cap | $1.27B (Sweet Spot $2B-$80B: No) |
| Price | 20.58 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.095 / 0.762 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.8048 / 0.6717 / 1.198 |
| Primary 0.45d Spread / OI / DTE | 32.46% / 61 / 57 |
| 25d Skew Norm / 5d Delta | 0.0232 / -0.0022 |
| 25d Call Wing (Spread / OI) | 23.31% / 235.0 |
| 25d Put Wing (Spread / OI) | 17.89% / 504.0 |
| Risk Note |  | convexity_gate: spread 32.5%; OI 61 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-17 (days: 53, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.15%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-24 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 7% / +5.0 |
| 10-K Corpus / Degraded | 14756 chars / No |
| WIP Inventory Stall | Yes — Flagged |
| Primary Risk | No fortress balance sheet (AltmanZ 0.40); channel inventory write-downs; exiting markets; high customer concentration (top 3 = 35.8%); no rebound floor. |
| Tribunal Summary | SolarEdge exhibits severe financial distress (AltmanZ 0.40) with $405M net loss. Material channel inventory issues ($50M write-down) and market exits confirm fragility. High customer concentration and lack of fortress cash/FCF eliminate bear trap risk, supporting the PUT thesis. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ENPH]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 28.79% | 5.89 | 0.8392 | 9.76% | 0.0669 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $27.78 was 34% above SEDG's recorded price of $20.58 (18 analysts)
- **[medium] `price_sentiment_divergence`:** SEDG price down 3.3% with significantly lower volume (0 vs 2.51M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** SEDG price down 3.2% with significantly lower volume (0 vs 2.39M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-05, mat=0.722)
- [MODIFIED] In addition to the other information set forth in this report, you should carefully consider the risks set forth below and the risk factors as described in Part I, Item 1A, “Risk Factors”, in our Annu
- [MODIFIED] In particular, following the U.S. Supreme Court’s ruling, the U.S. Administration imposed a temporary 10% import surcharge under Section 122 of the Trade Act of 1974 (“Section 122”) on substantially a
<!-- STAGE5_END -->
