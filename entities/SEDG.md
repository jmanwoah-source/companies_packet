---
ticker: SEDG
name: "SolarEdge Technologies, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -67.53
quant_composite_score: 16.24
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
s5_d30: 1.22
s5_sv_pct: 28.79
s5_dtc: 5.89
s5_pc_vol: 0.839
s5_em_5d_pct: 9.76
s5_div: 0.143
s5_wc_mat: 0.722
s5_updated: "2026-12-28"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
wiki_state_hash: 6ed355eef55f3d2a105afaa7fe010c08ad25c7336597e59c89e474db4ea02b4b
---

# SolarEdge Technologies, Inc. (SEDG)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -67.53 / 16.24 |
| Market Cap | $1.27B (Sweet Spot $2B-$80B: No) |
| Price | 20.58 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.098 / 0.795 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.8266 / 0.6161 / 1.342 |
| Primary 0.45d Spread / OI / DTE | 42.61% / 61 / 53 |
| 25d Skew Norm / 5d Delta | 0.0469 / 0.0663 |
| 25d Call Wing (Spread / OI) | 94.34% / 236.0 |
| 25d Put Wing (Spread / OI) | 59.65% / 508.0 |
| Risk Note |  | convexity_gate: spread 42.6%; OI 61 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-17 (days: 51, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ENPH]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.22 | 28.79% | 5.89 | 0.8392 | 9.76% | 0.1427 | 0.722 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $27.44 was 33% above SEDG's recorded price of $20.58 (18 analysts)
- **[medium] `price_sentiment_divergence`:** SEDG price down 3.3% with significantly lower volume (0 vs 2.51M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** SEDG price down 3.2% with significantly lower volume (0 vs 2.39M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-05, mat=0.722)
- [MODIFIED] In addition to the other information set forth in this report, you should carefully consider the risks set forth below and the risk factors as described in Part I, Item 1A, “Risk Factors”, in our Annu
- [MODIFIED] In particular, following the U.S. Supreme Court’s ruling, the U.S. Administration imposed a temporary 10% import surcharge under Section 122 of the Trade Act of 1974 (“Section 122”) on substantially a
<!-- STAGE5_END -->
