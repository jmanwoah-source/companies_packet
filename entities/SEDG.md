---
ticker: SEDG
name: "SolarEdge Technologies, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -75.43
quant_composite_score: 12.28
market_cap: 1310108704.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 12.56
s5_sv_pct: 49.43
s5_dtc: 3.52
s5_pc_vol: 0.356
s5_em_5d_pct: 11.68
s5_div: 0.042
s5_wc_mat: 0.722
s5_updated: "2026-12-09"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/neutral
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
- signal/sympathy_lag
wiki_state_hash: e062bd7985306acd5221b73d95fdb76f9166fea3df0f88ed111907fa67cfd084
---

# SolarEdge Technologies, Inc. (SEDG)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -75.43 / 12.28 |
| Market Cap | $1.31B (Sweet Spot $2B-$80B: No) |
| Price | 21.16 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.106 / 0.942 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 37 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 57.14% / 1286.0 |
| 25d Put Wing (Spread / OI) | 20.00% / 663.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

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
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ENPH]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 12.56 | 49.43% | 3.52 | 0.356 | 11.68% | 0.042 | 0.722 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ENPH]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $29.17 was 44% above SEDG's recorded price of $20.16 (18 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SEDG surged to 362% of volume, well above its 20-day avg of 21%
- **[medium] `short_interest_spike`:** Short interest in SEDG rose 21% to 12.51M shares (20.6% of float, ~3.5 days to cover)

### SEC Item 1A Risk Diff (10-Q 2026-11-05, mat=0.722)
- [MODIFIED] In addition to the other information set forth in this report, you should carefully consider the risks set forth below and the risk factors as described in Part I, Item 1A, “Risk Factors”, in our Annu
- [MODIFIED] In particular, following the U.S. Supreme Court’s ruling, the U.S. Administration imposed a temporary 10% import surcharge under Section 122 of the Trade Act of 1974 (“Section 122”) on substantially a
<!-- STAGE5_END -->
