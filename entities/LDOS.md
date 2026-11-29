---
ticker: LDOS
name: "Leidos Holdings, Inc."
pillar: DEFENSE
tier: EMERGING_EDGE
net_score: 60.31
quant_composite_score: 80.15
market_cap: 16076501100.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 42.03
s5_dtc: 2.64
s5_pc_vol: 0.773
s5_em_5d_pct: 5.64
s5_div: -0.066
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
wiki_state_hash: 3b9514f65950983fe51f202defac02c73c9db6c1efa97278cdb73bd24a0b076d
---

# Leidos Holdings, Inc. (LDOS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 60.31 / 80.15 |
| Market Cap | $16.08B (Sweet Spot $2B-$80B: Yes) |
| Price | 131.78 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.614 / 0.021 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3729 / 0.3191 / 1.169 |
| Primary 0.45d Spread / OI / DTE | 31.93% / 56 / 48 |
| 25d Skew Norm / 5d Delta | 0.1437 / N/A |
| 25d Call Wing (Spread / OI) | 43.81% / 19.0 |
| 25d Put Wing (Spread / OI) | 60.00% / 38.0 |
| Risk Note |  | convexity_gate: spread 31.9%; OI 56 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: SHLD (2.68%), JEDI (1.34%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-03T05:47Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 45% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Customer Concentration | 49.0% |
| Primary Risk | Structural dependence on a single customer (U.S. DoW/IC) representing ~49% of revenue creates acute exposure to budgetary volatility and the immediate operational disruption caused by the DHS shutdown. |
| Tribunal Summary | Leidos is a high-beta proxy for U.S. defense discretionary spending, with nearly half of its revenue tied to the DoW and Intelligence Community. The 10-K explicitly flags the February 2026 DHS shutdown as a current operational headwind, signaling that political gridlock is already impacting cash flow and contract execution. While the company is shrinking its share count (negative dilution) and margins are stable, the 'fortress' status is compromised by the binary risk of federal budget cuts or continued appropriations delays. The shift toward multiple-award contracts and IDIQ vehicles is erodi |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CACI]], [[LHX]], [[PSN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 42.03% | 2.64 | 0.7727 | 5.64% | -0.0664 | 0.0 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** LDOS shows unusual volume drop: 399.72K vs 901.91K average (0.4x normal), indicating decreased interest or consolidation phase
- **[high] `company_kpi_trend`:** LDOS: Free Cash Flow down 30.0% year over year, Q3 2025 to Q3 2026 (unfavorable)
- **[medium] `company_kpi_trend`:** LDOS: Adjusted EPS (Non-GAAP) up 18.7% year over year, Q3 2025 to Q3 2026 (favorable)
<!-- STAGE5_END -->
