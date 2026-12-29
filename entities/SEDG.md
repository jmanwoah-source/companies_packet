---
ticker: SEDG
name: "SolarEdge Technologies, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -62.6
quant_composite_score: 18.7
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
s5_d30: -9.54
s5_sv_pct: 41.82
s5_dtc: 5.89
s5_pc_vol: 0.731
s5_em_5d_pct: 10.17
s5_div: 0.189
s5_wc_mat: 0.722
s5_updated: "2026-12-29"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/sympathy_lag
wiki_state_hash: 1fb8b2a4021800959b94d3d353a3bcd81317d57d732c8d08b45c9404f57af8c7
---

# SolarEdge Technologies, Inc. (SEDG)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -62.60 / 18.70 |
| Market Cap | $1.27B (Sweet Spot $2B-$80B: No) |
| Price | 20.58 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.128 / 0.752 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.8160 / 0.5731 / 1.424 |
| Primary 0.45d Spread / OI / DTE | 39.19% / 61 / 52 |
| 25d Skew Norm / 5d Delta | -0.0396 / -0.0628 |
| 25d Call Wing (Spread / OI) | 32.18% / 286.0 |
| 25d Put Wing (Spread / OI) | 46.31% / 505.0 |
| Risk Note |  | convexity_gate: spread 39.2%; OI 61 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-17 (days: 50, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ENPH]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 41.82% | 5.89 | 0.7311 | 10.17% | 0.1893 | 0.722 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ENPH]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $26.61 was 27% above SEDG's recorded price of $20.82 (18 analysts)
- **[medium] `price_sentiment_divergence`:** SEDG price down 3.3% with significantly lower volume (0 vs 2.51M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** SEDG price down 3.2% with significantly lower volume (0 vs 2.39M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-05, mat=0.722)
- [MODIFIED] In addition to the other information set forth in this report, you should carefully consider the risks set forth below and the risk factors as described in Part I, Item 1A, “Risk Factors”, in our Annu
- [MODIFIED] In particular, following the U.S. Supreme Court’s ruling, the U.S. Administration imposed a temporary 10% import surcharge under Section 122 of the Trade Act of 1974 (“Section 122”) on substantially a
<!-- STAGE5_END -->
