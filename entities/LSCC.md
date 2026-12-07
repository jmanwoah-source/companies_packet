---
ticker: LSCC
name: "Lattice Semiconductor Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 9.24
quant_composite_score: 54.62
market_cap: 20484766275.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.54
s5_sv_pct: 60.64
s5_dtc: 2.16
s5_pc_vol: 0.291
s5_em_5d_pct: 11.13
s5_div: -0.029
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 8a2d91a5c393797337ed6946e4d58cc3dd1234c51691f6ed4abc91cb68373f07
---

# Lattice Semiconductor Corporation (LSCC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 9.24 / 54.62 |
| Market Cap | $20.48B (Sweet Spot $2B-$80B: Yes) |
| Price | 144.03 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.699 / 0.621 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8038 / 1.2183 / 0.660 |
| Primary 0.45d Spread / OI / DTE | 24.88% / 401 / 39 |
| 25d Skew Norm / 5d Delta | 0.0101 / -0.1366 |
| 25d Call Wing (Spread / OI) | 31.37% / 104.0 |
| 25d Put Wing (Spread / OI) | 52.80% / 49.0 |
| Risk Note |  | convexity_gate: spread 24.9% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (3.53%), QTUM (1.43%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-09 / N/A |
| Triage / Kill Risk / Score Adj | N/A / 2000% / N/A |
| 10-K Corpus / Degraded | 0 chars / No |
| Customer Concentration | unknown% |
| WIP Inventory Stall | Yes — low |
| Primary Risk | none |
| Tribunal Summary | A=65 B=58 C=55 fin=60 mc=14915990600 kill=20% MODERATE_BULL |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MCHP]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 60.64% | 2.16 | 0.2911 | 11.13% | -0.0286 | None |

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on LSCC surged to 33% of volume, well above its 20-day avg of 20%
- **[medium] `sentiment_price_divergence`:** LSCC sentiment reads bullish (0.40) while the share price fell 1.6% on Dec 6
- **[medium] `volume_spike_anomaly`:** LSCC shows unusual volume spike: 7.84M vs 3.44M average (2.3x normal), indicating increased interest or potential news catalyst
<!-- STAGE5_END -->
