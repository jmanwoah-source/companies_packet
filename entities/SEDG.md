---
ticker: SEDG
name: "SolarEdge Technologies, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -66.28
quant_composite_score: 16.86
market_cap: 1180707608.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 5.35
s5_sv_pct: 55.58
s5_dtc: 3.15
s5_pc_vol: 0.646
s5_em_5d_pct: 11.48
s5_div: -0.537
s5_wc_mat: 0.722
s5_updated: "2026-12-14"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/sympathy_lag
wiki_state_hash: 24694956c321f86cbd5afb1e739c7bac5cdb3b506bc228f4d6a809cf6f4931eb
---

# SolarEdge Technologies, Inc. (SEDG)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -66.28 / 16.86 |
| Market Cap | $1.18B (Sweet Spot $2B-$80B: No) |
| Price | 19.07 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.074 / 0.752 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.8853 / 0.6847 / 1.293 |
| Primary 0.45d Spread / OI / DTE | 41.99% / 734 / 32 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 52.78% / 1039.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: spread 42.0% |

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
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ENPH]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.35 | 55.58% | 3.15 | 0.6465 | 11.48% | -0.5374 | 0.722 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ENPH]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** SEDG sentiment reads bullish (0.50) while the share price fell 4.1% on Dec 10
- **[medium] `analyst_target_divergence`:** Analyst mean target $29.17 was 52% above SEDG's recorded price of $19.07 (18 analysts)
- **[medium] `price_sentiment_divergence`:** SEDG price down 4.1% with lower than average volume (1.65M vs 3.27M average, 0.5x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-05, mat=0.722)
- [MODIFIED] In addition to the other information set forth in this report, you should carefully consider the risks set forth below and the risk factors as described in Part I, Item 1A, “Risk Factors”, in our Annu
- [MODIFIED] In particular, following the U.S. Supreme Court’s ruling, the U.S. Administration imposed a temporary 10% import surcharge under Section 122 of the Trade Act of 1974 (“Section 122”) on substantially a
<!-- STAGE5_END -->
