---
ticker: STM
name: "STMicroelectronics N.V."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -61.54
quant_composite_score: 19.23
market_cap: 39993987062.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.1
s5_sv_pct: 30.69
s5_dtc: 1.29
s5_pc_vol: 1.145
s5_em_5d_pct: 6.46
s5_div: 0.016
s5_wc_mat: null
s5_updated: "2026-12-28"
tags:
- pillar/semi_subsystems
- etf/grid
- etf/qtum
- etf/smh
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
wiki_state_hash: ced7aa958e0a4a4690f6a9d5df5295eec0ee12da7e41071bc02509db3e15557c
---

# STMicroelectronics N.V. (STM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -61.54 / 19.23 |
| Market Cap | $39.99B (Sweet Spot $2B-$80B: Yes) |
| Price | 44.83 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.243 / 0.853 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 53 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 48.89% / 161.0 |
| 25d Put Wing (Spread / OI) | 20.00% / 392.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-28 (days: 31, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: QTUM (1.19%), SMH (1.12%), GRID (0.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ADI]], [[MCHP]], [[NXPI]], [[ON]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.1 | 30.69% | 1.29 | 1.1447 | 6.46% | 0.0156 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $67.27 was 50% above STM's recorded price of $44.83 (13 analysts)
- **[medium] `sentiment_price_divergence`:** STM sentiment reads bullish (0.50) while the share price fell 1.0% on Dec 24
- **[high] `volume_drop_anomaly`:** STM shows unusual volume drop: 2.41M vs 8.24M average (0.3x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
