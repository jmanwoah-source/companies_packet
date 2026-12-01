---
ticker: SBAC
name: "SBA Communications Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 30.25
quant_composite_score: 65.12
market_cap: 18549545640.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -21.95
s5_sv_pct: 52.25
s5_dtc: 2.91
s5_pc_vol: 0.176
s5_em_5d_pct: 4.74
s5_div: -0.137
s5_wc_mat: 0.471
s5_updated: "2026-12-01"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
wiki_state_hash: 463c8d7300f463ffa7f9afc89a87139005e0c01e1f5816131af7d0ddd237dd3a
---

# SBA Communications Corporation (SBAC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 30.25 / 65.12 |
| Market Cap | $18.55B (Sweet Spot $2B-$80B: Yes) |
| Price | 177.63 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.718 / 0.453 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3298 / 0.3753 / 0.879 |
| Primary 0.45d Spread / OI / DTE | 38.17% / 0 / 45 |
| 25d Skew Norm / 5d Delta | 0.0064 / N/A |
| 25d Call Wing (Spread / OI) | 68.70% / 2.0 |
| 25d Put Wing (Spread / OI) | 60.74% / 7.0 |
| Risk Note |  | convexity_gate: spread 38.2%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (5.19%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[AMT]], [[CCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -21.95 | 52.25% | 2.91 | 0.1761 | 4.74% | -0.1374 | 0.471 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $222.19 sits 25% above current price $177.63 for SBAC (21 analysts)
- **[medium] `volume_drop_anomaly`:** SBAC shows unusual volume drop: 345.44K vs 828.13K average (0.4x normal), indicating decreased interest or consolidation phase
- **[high] `company_kpi_trend`:** SBAC: Site Development Revenues down 36.0% year over year, Q3 2025 to Q3 2026 (unfavorable)

### SEC Item 1A Risk Diff (10-K 2026-02-27, mat=0.471)
- [MODIFIED] Recently, the U.S. wireless service provider market has reduced to three nationwide wireless service providers, AT&T Wireless, T-Mobile, and Verizon Wireless, and our dependence on these three wireles
- [MODIFIED] Tigo (1) 11.3% 5.8% 5.6% (1)The increase in site leasing revenue derived from Tigo was due to the sites purchased from Millicom during the year ended December 31, 2025.
<!-- STAGE5_END -->
