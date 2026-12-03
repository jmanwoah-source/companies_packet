---
ticker: IONQ
name: "IonQ, Inc."
pillar: NEXTGEN_COMPUTE
tier: MIRAGE_SHORT
net_score: -83.26
quant_composite_score: 8.37
market_cap: 10798601110.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 20.64
s5_sv_pct: 48.13
s5_dtc: 2.15
s5_pc_vol: 0.365
s5_em_5d_pct: 11.96
s5_div: -0.257
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/sympathy_lag
wiki_state_hash: 10365218f76bb04bc44e7bc9c90fc819f5f4f08a3fe9ce28944b743d71679fca
---

# IonQ, Inc. (IONQ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -83.26 / 8.37 |
| Market Cap | $10.80B (Sweet Spot $2B-$80B: Yes) |
| Price | 24.97 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.090 / 1.107 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8913 / 1.3179 / 0.676 |
| Primary 0.45d Spread / OI / DTE | 31.93% / 0 / 50 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 110.64% / 0.0 |
| Risk Note |  | convexity_gate: spread 31.9%; OI 0 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INFQ]], [[QBTS]], [[QNT]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 20.64 | 48.13% | 2.15 | 0.3647 | 11.96% | -0.2572 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[QBTS]]

### PRO Anomalies
- **[medium] `analyst_called_it`:** IONQ rose 28.5% over the 5 sessions to Dec 2. Jefferies raised its price target to $80 on Sep 9, 76 days before the move began. Of the 6 firms that published a price target on IONQ in the 90 days before the move, 2 had revised upward, 2 had revised downward and 2 left targets unchanged.
- **[medium] `analyst_target_divergence`:** Analyst mean target $54.28 sat 88% above IONQ's price of $28.79 when this signal was computed (14 analysts)
- **[medium] `options_pc_ratio_extreme`:** IONQ put/call volume ratio fell to the 2nd percentile of its 1-year range (0.32): call activity is unusually dominant relative to this stock's own history.

### Active Narratives
- IonQ Reports 336% Revenue Growth and Raises Full-Year Guidance *(sent=0.2916666666666667)*
- IonQ shares plunge 9% after $2 billion capital raise priced at $40 per share *(sent=-0.07142857142857142)*
<!-- STAGE5_END -->
