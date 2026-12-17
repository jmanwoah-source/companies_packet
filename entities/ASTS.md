---
ticker: ASTS
name: "AST SpaceMobile, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -50.81
quant_composite_score: 24.6
market_cap: 9793431322.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 40.0
s5_sv_pct: 63.32
s5_dtc: 3.74
s5_pc_vol: 0.285
s5_em_5d_pct: 14.3
s5_div: 0.124
s5_wc_mat: 0.742
s5_updated: "2026-12-17"
tags:
- pillar/defense
- etf/jedi
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 7f408e1945081ce9f723cfff4bcc7e295e3dee24c6c15e12cddf815224df474c
---

# AST SpaceMobile, Inc. (ASTS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -50.81 / 24.60 |
| Market Cap | $9.79B (Sweet Spot $2B-$80B: Yes) |
| Price | 23.91 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.289 / 0.765 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.9667 / 0.9159 / 1.056 |
| Primary 0.45d Spread / OI / DTE | 55.79% / 25 / 43 |
| 25d Skew Norm / 5d Delta | 0.1562 / 0.1350 |
| 25d Call Wing (Spread / OI) | 73.02% / 16.0 |
| 25d Put Wing (Spread / OI) | 58.14% / 213.0 |
| Risk Note |  | convexity_gate: spread 55.8%; OI 25 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (2.74%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[IRDM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 40.0 | 63.32% | 3.74 | 0.2851 | 14.3% | 0.1239 | 0.742 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $55.68 was 141% above ASTS's recorded price of $23.02 (12 analysts)
- **[medium] `options_pc_ratio_extreme`:** ASTS put/call volume ratio fell to the 2nd percentile of its 1-year range (0.29): call activity is unusually dominant relative to this stock's own history.
- **[medium] `sentiment_price_divergence`:** ASTS sentiment reads bullish (0.28) while the share price fell 2.0% on Dec 14

### SEC Item 1A Risk Diff (10-Q 2026-11-09, mat=0.742)
- [MODIFIED] Item 1A. Risk Factors. For a detailed discussion of the risks and uncertainties related to our business, please refer to the section titled “Risk Factors” in our Annual Report on Form 10-K for the yea
- [MODIFIED] We rely on third parties to launch our satellites. If we fail to find third parties to launch our satellites or if the third parties fail to perform or delay their performance, the SpaceMobile Service
<!-- STAGE5_END -->
