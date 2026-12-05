---
ticker: NBIS
name: "Nebius Group N.V."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -17.16
quant_composite_score: 41.42
market_cap: 24396000000.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 39.81
s5_sv_pct: 50.0
s5_dtc: 1.72
s5_pc_vol: 0.692
s5_em_5d_pct: 14.64
s5_div: 0.135
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 6c727de619ac4ba78f263f7f8a4bd9f2425d30a59105db57c4fdd35e4c88ed8b
---

# Nebius Group N.V. (NBIS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -17.16 / 41.42 |
| Market Cap | $24.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 101.65 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.517 / 0.665 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0574 / 1.7446 / 0.606 |
| Primary 0.45d Spread / OI / DTE | 12.73% / 16 / 49 |
| 25d Skew Norm / 5d Delta | 0.1065 / -0.0181 |
| 25d Call Wing (Spread / OI) | 55.84% / 6.0 |
| 25d Put Wing (Spread / OI) | 42.94% / 10.0 |
| Risk Note |  | convexity_gate: OI 16 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.71%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[CRWV]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 39.81 | 50.0% | 1.72 | 0.6922 | 14.64% | 0.1352 | None |

### PRO Anomalies
- **[high] `analyst_called_it`:** NBIS rose 35.1% over the 5 sessions to Dec 3. BNP Paribas raised its price target to $399 on Sep 24, 62 days before the move began. Of the 6 firms that published a price target on NBIS in the 90 days before the move, 1 had revised upward, 2 had revised downward and 3 left targets unchanged.
- **[medium] `analyst_target_divergence`:** Analyst mean target $226.62 was 97% above NBIS's $114.85 price on Dec 4 (21 analysts)
- **[medium] `options_pc_ratio_extreme`:** NBIS put/call volume ratio fell to the 5th percentile of its 1-year range (0.51): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
