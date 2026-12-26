---
ticker: IONQ
name: "IonQ, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -81.72
quant_composite_score: 9.14
market_cap: 14358596414.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -10.48
s5_sv_pct: 52.66
s5_dtc: 1.47
s5_pc_vol: 0.263
s5_em_5d_pct: 10.1
s5_div: 0.352
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 63c4335d792aa9ad71e15180922b69bce2d6424e67d29f4a65b2efc1b81138be
---

# IonQ, Inc. (IONQ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -81.72 / 9.14 |
| Market Cap | $14.36B (Sweet Spot $2B-$80B: Yes) |
| Price | 31.02 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.171 / 1.147 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7727 / 1.1386 / 0.679 |
| Primary 0.45d Spread / OI / DTE | 10.39% / 445 / 57 |
| 25d Skew Norm / 5d Delta | 0.0362 / -0.0326 |
| 25d Call Wing (Spread / OI) | 4.62% / 1591.0 |
| 25d Put Wing (Spread / OI) | 17.46% / 642.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-24 (days: 60, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.43%), QTUM (1.07%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 45% / -5.0 |
| 10-K Corpus / Degraded | 10078 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 4.09) and recent $2B capital raise provide liquidity cushion, mitigating immediate bankruptcy risk despite weak fundamentals (PiotroskiF 2). |
| Tribunal Summary | High AltmanZ (4.09) and recent $2B raise create a 'Fortress' scenario, reducing immediate downside risk. Weak PiotroskiF (2) and accumulated deficit ($1.19B) confirm fragility, but liquidity is strong. Bear trap risk is moderate due to cash runway. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INFQ]], [[QBTS]], [[QNT]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.48 | 52.66% | 1.47 | 0.263 | 10.1% | 0.3516 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[INFQ]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $53.46 was 72% above IONQ's recorded price of $31.02 (15 analysts)
- **[high] `options_pc_ratio_extreme`:** IONQ put/call volume ratio fell to the 1st percentile of its 1-year range (0.26): call activity is unusually dominant relative to this stock's own history.
- **[medium] `volume_drop_anomaly`:** IONQ shows unusual volume drop: 11.18M vs 30.67M average (0.4x normal), indicating decreased interest or consolidation phase

### Active Narratives
- IonQ Reports 336% Revenue Growth and Raises Full-Year Guidance *(sent=0.2916666666666667)*
- IonQ shares plunge 9% after $2 billion capital raise priced at $40 per share *(sent=-0.07142857142857142)*
<!-- STAGE5_END -->
