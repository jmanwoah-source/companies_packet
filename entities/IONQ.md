---
ticker: IONQ
name: "IonQ, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -80.94
quant_composite_score: 9.53
market_cap: 14358596414.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -22.55
s5_sv_pct: 55.95
s5_dtc: 1.47
s5_pc_vol: 0.285
s5_em_5d_pct: 12.03
s5_div: -0.093
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
wiki_state_hash: 5339762be220431a44ca2db1a5d2ec7150f553d5a9282c0d9c3578b9e01365d5
---

# IonQ, Inc. (IONQ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -80.94 / 9.53 |
| Market Cap | $14.36B (Sweet Spot $2B-$80B: Yes) |
| Price | 31.02 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.177 / 1.133 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8528 / 1.1608 / 0.735 |
| Primary 0.45d Spread / OI / DTE | 1.27% / 947 / 51 |
| 25d Skew Norm / 5d Delta | -0.0412 / -0.0774 |
| 25d Call Wing (Spread / OI) | 16.33% / 978.0 |
| 25d Put Wing (Spread / OI) | 9.48% / 1138.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-24 (days: 56, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[INFQ]], [[QBTS]], [[QNT]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -22.55 | 55.95% | 1.47 | 0.2851 | 12.03% | -0.093 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $53.46 was 66% above IONQ's recorded price of $32.05 (15 analysts)
- **[high] `mentions_3std_deviation`:** IONQ Mentions is significantly above, 5.3 standard deviations above baseline (current: 134.00, baseline: 27.90)
- **[medium] `mention_anomaly`:** IONQ experiencing significant mention volume spike: 134 mentions (3.7σ above its recent baseline)

### Active Narratives
- IonQ Reports 336% Revenue Growth and Raises Full-Year Guidance *(sent=0.2916666666666667)*
- IonQ shares plunge 9% after $2 billion capital raise priced at $40 per share *(sent=-0.07142857142857142)*
<!-- STAGE5_END -->
