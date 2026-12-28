---
ticker: IONQ
name: "IonQ, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -79.4
quant_composite_score: 10.3
market_cap: 14358596414.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -13.72
s5_sv_pct: 52.66
s5_dtc: 1.47
s5_pc_vol: 0.263
s5_em_5d_pct: 10.1
s5_div: 0.218
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 20525b22480e90d594af4bcbe8b809786ad5a9878cf2e3217c884fe01563824b
---

# IonQ, Inc. (IONQ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -79.40 / 10.30 |
| Market Cap | $14.36B (Sweet Spot $2B-$80B: Yes) |
| Price | 31.02 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.187 / 1.107 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7924 / 1.1343 / 0.699 |
| Primary 0.45d Spread / OI / DTE | 21.90% / 139 / 53 |
| 25d Skew Norm / 5d Delta | -0.0133 / -0.0379 |
| 25d Call Wing (Spread / OI) | 9.30% / 1682.0 |
| 25d Put Wing (Spread / OI) | 24.18% / 708.0 |
| Risk Note |  | convexity_gate: spread 21.9% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-24 (days: 58, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[INFQ]], [[QBTS]], [[QNT]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -13.72 | 52.66% | 1.47 | 0.263 | 10.1% | 0.2176 | 0.0 |

### PRO Anomalies
- **[high] `options_pc_ratio_extreme`:** IONQ put/call volume ratio fell to the 1st percentile of its 1-year range (0.26): call activity is unusually dominant relative to this stock's own history.
- **[medium] `analyst_target_divergence`:** Analyst mean target $53.46 was 72% above IONQ's recorded price of $31.02 (15 analysts)
- **[high] `options_pc_ratio_extreme`:** IONQ put/call volume ratio fell to the 1st percentile of its 1-year range (0.26): call activity is unusually dominant relative to this stock's own history.

### Active Narratives
- IonQ Reports 336% Revenue Growth and Raises Full-Year Guidance *(sent=0.2916666666666667)*
- IonQ shares plunge 9% after $2 billion capital raise priced at $40 per share *(sent=-0.07142857142857142)*
<!-- STAGE5_END -->
