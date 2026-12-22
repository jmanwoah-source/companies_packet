---
ticker: SEDG
name: "SolarEdge Technologies, Inc."
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -67.21
quant_composite_score: 16.4
market_cap: 1351591352.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -17.66
s5_sv_pct: 48.54
s5_dtc: 3.15
s5_pc_vol: 0.279
s5_em_5d_pct: 10.45
s5_div: -0.085
s5_wc_mat: 0.722
s5_updated: "2026-12-18"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/watchlist
- gate/note_low_liq
- signal/filing_risk
- signal/sympathy_lag
wiki_state_hash: 2e20aebd44d2b30d84527ebcdbc43883e7d7d3bae573b4166ccbf57f99df05d6
---

# SolarEdge Technologies, Inc. (SEDG)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -67.21 / 16.40 |
| Market Cap | $1.35B (Sweet Spot $2B-$80B: No) |
| Price | 21.83 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.078 / 0.770 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.8015 / 0.6427 / 1.247 |
| Primary 0.45d Spread / OI / DTE | 42.11% / 45 / 59 |
| 25d Skew Norm / 5d Delta | 0.0255 / -0.0106 |
| 25d Call Wing (Spread / OI) | 52.41% / 215.0 |
| 25d Put Wing (Spread / OI) | 53.33% / 491.0 |
| Risk Note |  | convexity_gate: spread 42.1%; OI 45 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-17 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.15%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-22 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 10% / +5.0 |
| 10-K Corpus / Degraded | 14747 chars / No |
| WIP Inventory Stall | Yes — Flagged |
| Primary Risk | No fortress balance sheet (AltmanZ 0.40). Management explicitly de-emphasizes markets and writes down channel inventory, confirming fragility rather than a rebound floor. |
| Tribunal Summary | SolarEdge exhibits severe financial distress (AltmanZ 0.40) and operational headwinds. Management admits to exiting underperforming markets and taking a $50M hit on channel inventory, indicating weak demand and liquidity pressure. No evidence of a turnaround inflection or fortress cash position to support a short squeeze. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ENPH]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -17.66 | 48.54% | 3.15 | 0.279 | 10.45% | -0.0848 | 0.722 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ENPH]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $27.78 was 39% above SEDG's recorded price of $19.98 (18 analysts)
- **[high] `mentions_3std_deviation`:** SEDG Mentions is significantly above, 4.2 standard deviations above baseline (current: 17.00, baseline: 4.33)
- **[medium] `sentisense_score_3std_deviation`:** SEDG SentiSense Score is significantly below, 3.5 standard deviations below baseline (current: -32.49, baseline: -2.58)

### SEC Item 1A Risk Diff (10-Q 2026-11-05, mat=0.722)
- [MODIFIED] In addition to the other information set forth in this report, you should carefully consider the risks set forth below and the risk factors as described in Part I, Item 1A, “Risk Factors”, in our Annu
- [MODIFIED] In particular, following the U.S. Supreme Court’s ruling, the U.S. Administration imposed a temporary 10% import surcharge under Section 122 of the Trade Act of 1974 (“Section 122”) on substantially a
<!-- STAGE5_END -->
