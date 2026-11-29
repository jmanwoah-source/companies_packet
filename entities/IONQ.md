---
ticker: IONQ
name: "IonQ, Inc."
pillar: NEXTGEN_COMPUTE
tier: WATCHLIST
net_score: -78.47
quant_composite_score: 10.77
market_cap: 10798601110.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 7.6
s5_sv_pct: 46.7
s5_dtc: 2.15
s5_pc_vol: 0.336
s5_em_5d_pct: 12.78
s5_div: 0.181
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/note_convexity
wiki_state_hash: c85cbacaed0110b297478e19f87a12ebd6c54764c6bc0b59a6b9e32000b2a360
---

# IonQ, Inc. (IONQ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -78.47 / 10.77 |
| Market Cap | $10.80B (Sweet Spot $2B-$80B: Yes) |
| Price | 24.97 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.064 / 0.963 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.03%), QTUM (0.63%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-07T13:34Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 65% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Primary Risk | Severe gross margin erosion (-303 bps QoQ) and widening operating losses ($510M net loss) threaten the viability of the growth thesis, despite the psfv_carveout de-risking the dilution vector. |
| Tribunal Summary | IonQ is burning cash at an accelerating rate, with net losses tripling from $157M in 2023 to $510M in 2025, while gross margins collapsed by over 300 basis points quarter-over-quarter. Although the 31.94% share count growth is technically accretive to fundamental velocity (PSFV 2.20) and backed by a 50% jump in deferred revenue, the underlying unit economics are deteriorating rapidly. The company admits to 'significant barriers' in producing scalable quantum computers and faces a 'high degree of risk' regarding the obsolescence of its technology. With an Altman Z-score of 2.64 (below the 4.5 s |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[INFQ]], [[QBTS]], [[QNT]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 7.6 | 46.7% | 2.15 | 0.3362 | 12.78% | 0.1806 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $54.28 sits 117% above current price $24.97 for IONQ (14 analysts)
- **[medium] `sentiment_anomaly`:** IONQ showing significant sentiment anomaly: 0.74 (2.1σ above its recent baseline)
- **[medium] `options_pc_ratio_extreme`:** IONQ put/call volume ratio fell to the 2nd percentile of its 1-year range (0.34): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
