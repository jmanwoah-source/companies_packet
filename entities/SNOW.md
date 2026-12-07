---
ticker: SNOW
name: "Snowflake Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -56.09
quant_composite_score: 21.95
market_cap: 103437432000.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 13.41
s5_sv_pct: 54.48
s5_dtc: 3.66
s5_pc_vol: 0.55
s5_em_5d_pct: 7.49
s5_div: -0.126
s5_wc_mat: 0.024
s5_updated: "2026-12-07"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 6b211ed4615c5af677ea9a35824672c1cad58345cb5349c72135ea832f1da72d
---

# Snowflake Inc. (SNOW)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -56.09 / 21.95 |
| Market Cap | $103.44B (Sweet Spot $2B-$80B: No) |
| Price | 293.19 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.239 / 0.779 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5427 / 0.5576 / 0.973 |
| Primary 0.45d Spread / OI / DTE | 20.91% / 3 / 46 |
| 25d Skew Norm / 5d Delta | 0.1087 / 0.1371 |
| 25d Call Wing (Spread / OI) | 17.94% / 6.0 |
| 25d Put Wing (Spread / OI) | 27.75% / 0.0 |
| Risk Note |  | convexity_gate: spread 20.9%; OI 3 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-02 (days: -5, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.55%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ESTC]], [[MDB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 13.41 | 54.48% | 3.66 | 0.5496 | 7.49% | -0.1261 | 0.024 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** SNOW sentiment reads bullish (1.00) while the share price fell 1.6% on Dec 6
- **[medium] `analyst_reaction`:** After the Dec 2 print (after close), 5 of 42 covering firms have moved so far: 2 raised their target (Bernstein's Mark Moerdler to $369, Rosenblatt's Blair Abernethy to $390), 2 published a price target (StoneX's Yi Fu Lee to $400, Phillip Securities to $417), 1 lowered its target (Stifel's Brad Reback to $425). 37 firms have not published since.
- **[medium] `analyst_rating_acceleration`:** 3 analyst rating actions on SNOW in the last 7 days (reiterating only)
<!-- STAGE5_END -->
