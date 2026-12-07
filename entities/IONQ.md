---
ticker: IONQ
name: "IonQ, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -73.84
quant_composite_score: 13.08
market_cap: 13402028370.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "A_PLUS_LONG"
s5_d30: 47.9
s5_sv_pct: 40.5
s5_dtc: 2.15
s5_pc_vol: 0.735
s5_em_5d_pct: 16.29
s5_div: -0.328
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- action/a_plus_long
- signal/early_inst_bull
- signal/skew_extreme
wiki_state_hash: 9c7fc00f721852b35251eda238111cf2922ea8f73145ae6b0160057ee1bec7bd
---

# IonQ, Inc. (IONQ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -73.84 / 13.08 |
| Market Cap | $13.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 30.99 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.170 / 0.975 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9847 / 1.2687 / 0.776 |
| Primary 0.45d Spread / OI / DTE | 8.73% / 11828 / 39 |
| 25d Skew Norm / 5d Delta | 0.0316 / 0.0010 |
| 25d Call Wing (Spread / OI) | 7.36% / 12163.0 |
| 25d Put Wing (Spread / OI) | 9.39% / 6842.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.57%), QTUM (0.80%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 45% / -5.0 |
| 10-K Corpus / Degraded | 10078 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 4.09) and recent $2B capital raise provide liquidity cushion, mitigating immediate bankruptcy risk despite weak fundamentals (PiotroskiF 2). |
| Tribunal Summary | High AltmanZ (4.09) and recent $2B raise create a 'Fortress' scenario, reducing immediate downside risk. Weak PiotroskiF (2) and accumulated deficit ($1.19B) confirm fragility, but liquidity is strong. Bear trap risk is moderate due to cash runway. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `A_PLUS_LONG` | **Signal Hubs:** [[HUB_SIGNAL_A_PLUS_LONG]]
- **Sympathy Peers:** [[INFQ]], [[QBTS]], [[QNT]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 47.9 | 40.5% | 2.15 | 0.735 | 16.29% | -0.3276 | None |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** IONQ 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `volume_spike_anomaly`:** IONQ shows unusual volume spike: 74.76M vs 31.39M average (2.4x normal), indicating increased interest or potential news catalyst
- **[medium] `analyst_target_divergence`:** Analyst mean target $54.28 was 75% above IONQ's recorded price of $30.99 (14 analysts)

### Active Narratives
- IonQ Reports 336% Revenue Growth and Raises Full-Year Guidance *(sent=0.2916666666666667)*
- IonQ shares plunge 9% after $2 billion capital raise priced at $40 per share *(sent=-0.07142857142857142)*
<!-- STAGE5_END -->
