---
ticker: SEDG
name: "SolarEdge Technologies, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -62.6
quant_composite_score: 18.7
market_cap: 1180707608.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 25.25
s5_sv_pct: 46.96
s5_dtc: 3.15
s5_pc_vol: 2.072
s5_em_5d_pct: 12.03
s5_div: -0.117
s5_wc_mat: 0.722
s5_updated: "2026-12-11"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
wiki_state_hash: 469c47aec060d38590566f4367fa6f5aea9567457ae2d03fd00af204ed065243
---

# SolarEdge Technologies, Inc. (SEDG)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -62.60 / 18.70 |
| Market Cap | $1.18B (Sweet Spot $2B-$80B: No) |
| Price | 19.07 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.128 / 0.752 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.8632 / 0.7430 / 1.162 |
| Primary 0.45d Spread / OI / DTE | 42.17% / 734 / 35 |
| 25d Skew Norm / 5d Delta | 0.0003 / -0.0859 |
| 25d Call Wing (Spread / OI) | 74.29% / 1019.0 |
| 25d Put Wing (Spread / OI) | 61.09% / 758.0 |
| Risk Note |  | convexity_gate: spread 42.2% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.15%)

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
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ENPH]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 25.25 | 46.96% | 3.15 | 2.0717 | 12.03% | -0.1165 | 0.722 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $29.17 was 51% above SEDG's recorded price of $19.26 (18 analysts)
- **[medium] `sentiment_price_divergence`:** SEDG sentiment reads bullish (0.50) while the share price fell 4.1% on Dec 10
- **[medium] `price_sentiment_divergence`:** SEDG price down 4.1% with lower than average volume (1.65M vs 3.27M average, 0.5x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-05, mat=0.722)
- [MODIFIED] In addition to the other information set forth in this report, you should carefully consider the risks set forth below and the risk factors as described in Part I, Item 1A, “Risk Factors”, in our Annu
- [MODIFIED] In particular, following the U.S. Supreme Court’s ruling, the U.S. Administration imposed a temporary 10% import surcharge under Section 122 of the Trade Act of 1974 (“Section 122”) on substantially a
<!-- STAGE5_END -->
