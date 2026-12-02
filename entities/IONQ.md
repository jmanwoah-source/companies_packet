---
ticker: IONQ
name: "IonQ, Inc."
pillar: NEXTGEN_COMPUTE
tier: WATCHLIST
net_score: -77.95
quant_composite_score: 11.02
market_cap: 10798601110.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 25.79
s5_sv_pct: 46.93
s5_dtc: 2.15
s5_pc_vol: 0.322
s5_em_5d_pct: 12.03
s5_div: 0.0
s5_wc_mat: 0.0
s5_updated: "2026-12-02"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 5f312a2d3db16388dcaba7fae84fbdfa93b172fe66e4d5878d5049ac61f55df0
---

# IonQ, Inc. (IONQ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -77.95 / 11.02 |
| Market Cap | $10.80B (Sweet Spot $2B-$80B: Yes) |
| Price | 24.97 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.075 / 0.963 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.03%), QTUM (0.63%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-30 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 8981 chars / No |
| Primary Risk | High AltmanZ (3.54) and explosive revenue growth (336% YoY) create severe bear-trap risk. Fortress balance sheet supports continued burn for growth, contradicting distress thesis. |
| Tribunal Summary | PUT thesis relies on distress, but IONQ shows fortress liquidity (Z=3.54) and hyper-growth (336% rev growth). High cash burn is strategic for scale, not distress. Risk of squeeze on momentum. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[INFQ]], [[QBTS]], [[QNT]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 25.79 | 46.93% | 2.15 | 0.3218 | 12.03% | 0.0 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $54.28 sits 94% above current price $27.89 for IONQ (14 analysts)
- **[medium] `options_pc_ratio_extreme`:** IONQ put/call volume ratio fell to the 2nd percentile of its 1-year range (0.32): call activity is unusually dominant relative to this stock's own history.
- **[medium] `sentiment_price_divergence`:** IONQ sentiment reads bearish (-0.10) while the share price rose 5.2% on Nov 30

### Active Narratives
- IonQ Reports 336% Revenue Growth and Raises Full-Year Guidance *(sent=0.2916666666666667)*
- IonQ shares plunge 9% after $2 billion capital raise priced at $40 per share *(sent=-0.07142857142857142)*
<!-- STAGE5_END -->
