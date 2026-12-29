---
ticker: CRUS
name: "Cirrus Logic, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 82.43
quant_composite_score: 91.21
market_cap: 5450426151.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.45
s5_sv_pct: 49.61
s5_dtc: 5.14
s5_pc_vol: 1.0
s5_em_5d_pct: 4.81
s5_div: null
s5_wc_mat: 0.745
s5_updated: "2026-12-29"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
wiki_state_hash: 227182afd15c8129069cbff67a6896e557aeca9753f25a8bfacd6de7236051d9
---

# Cirrus Logic, Inc. (CRUS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 82.43 / 91.21 |
| Market Cap | $5.45B (Sweet Spot $2B-$80B: Yes) |
| Price | 109.31 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.995 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4062 / 0.4113 / 0.988 |
| Primary 0.45d Spread / OI / DTE | 77.19% / 2 / 52 |
| 25d Skew Norm / 5d Delta | -0.0084 / -0.0549 |
| 25d Call Wing (Spread / OI) | 180.49% / 0.0 |
| 25d Put Wing (Spread / OI) | 82.35% / 5.0 |
| Risk Note |  | convexity_gate: spread 77.2%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 35, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: XSD (2.59%), QTUM (1.15%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | CAUTION / 43% / -5.0 |
| 10-K Corpus / Degraded | 14552 chars / No |
| Primary Risk | Margin compression risk: CFO admits gross margins will drop from recent highs due to 'severe component cost headwinds' and tight wafer pricing, contradicting bullish margin expansion thesis. |
| Tribunal Summary | Bull trap risk: Management acknowledges 'severe' margin pressure and wafer cost headwinds from RF providers. Gross margins expected to decline from 51-53% peak. While backlog is strong, margin compression threatens EPS growth for 30-60 DTE call holders. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[SWKS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.45 | 49.61% | 5.14 | 1.0 | 4.81% | None | 0.745 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $136.67 was 25% above CRUS's recorded price of $109.14 (3 analysts)
- **[medium] `volume_drop_anomaly`:** CRUS shows unusual volume drop: 280.68K vs 604.99K average (0.5x normal), indicating decreased interest or consolidation phase
- **[high] `volume_drop_anomaly`:** CRUS shows unusual volume drop: 146.26K vs 631.71K average (0.2x normal), indicating decreased interest or consolidation phase

### SEC Item 1A Risk Diff (10-Q 2026-11-04, mat=0.745)
- [MODIFIED] second quarters of fiscal years 2027 and 2026, our ten largest end customers represented approximately 97 percent of our net sales. For the first six months of fiscal years 2027 and 2026, our ten larg
- [MODIFIED] We are subject to taxes in the U.S. and numerous foreign jurisdictions, including the United Kingdom (“U.K.”), where a number of our subsidiaries are organized. Due to economic and political condition
<!-- STAGE5_END -->
