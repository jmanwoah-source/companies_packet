---
ticker: IRDM
name: "Iridium Communications Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 59.26
quant_composite_score: 79.63
market_cap: 4845476557.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 5.53
s5_sv_pct: 63.33
s5_dtc: 3.86
s5_pc_vol: 1.562
s5_em_5d_pct: 5.36
s5_div: 0.435
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/defense
- etf/jedi
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
- signal/sympathy_lag
wiki_state_hash: 61b3e5588d7249e94c1d483434317712b2fc972d35b388cbfd21e23a8bd975be
---

# Iridium Communications Inc. (IRDM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 59.26 / 79.63 |
| Market Cap | $4.85B (Sweet Spot $2B-$80B: Yes) |
| Price | 45.72 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.834 / 0.254 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (1.97%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ASTS]], [[VSAT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.53 | 63.33% | 3.86 | 1.5625 | 5.36% | 0.4349 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ASTS]]

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on IRDM surged to 29% of volume, well above its 20-day avg of 18%
- **[medium] `sentiment_price_divergence`:** IRDM sentiment reads bearish (-0.20) while the share price rose 2.1% on Dec 1
- **[medium] `volume_spike_anomaly`:** IRDM shows unusual volume spike: 1.61M vs 801.20K average (2.0x normal), indicating increased interest or potential news catalyst
<!-- STAGE5_END -->
