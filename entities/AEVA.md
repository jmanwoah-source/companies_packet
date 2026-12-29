---
ticker: AEVA
name: "Aeva Technologies, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -81.29
quant_composite_score: 9.35
market_cap: 673800081.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 4.01
s5_sv_pct: 35.89
s5_dtc: 8.6
s5_pc_vol: 0.196
s5_em_5d_pct: 14.57
s5_div: 0.472
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: e96b9a12bbf1e3f3bafa15836b1e70d1b93ddd9af315eb9cf8949c4355101a86
---

# Aeva Technologies, Inc. (AEVA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -81.29 / 9.35 |
| Market Cap | $673.8M (Sweet Spot $2B-$80B: No) |
| Price | 9.64 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.173 / 1.138 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9201 / 1.0495 / 0.877 |
| Primary 0.45d Spread / OI / DTE | 66.67% / 130 / 52 |
| 25d Skew Norm / 5d Delta | -0.0107 / -0.0568 |
| 25d Call Wing (Spread / OI) | 140.00% / 25.0 |
| 25d Put Wing (Spread / OI) | 107.69% / 16.0 |
| Risk Note |  | convexity_gate: spread 66.7% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-25 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 14011 chars / No |
| Primary Risk | No bear traps. High distress (Z=-2.70) and cash burn risk outweigh short-term revenue growth. No fortress cash or major buyout floor. |
| Tribunal Summary | Thesis supported by severe financial distress (AltmanZ -2.70). While Q3 showed 50% revenue growth and first optical sales, the company is pre-profit with high burn. The JDA hyperscaler ramp is >12 months away, leaving significant execution risk and cash runway concerns for the 30-60 DTE window. No immediate squeeze catalysts. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[OUST]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 35.89% | 8.6 | 0.1964 | 14.57% | 0.4725 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $24.60 was 157% above AEVA's recorded price of $9.54 (5 analysts)
- **[high] `company_kpi_trend`:** AEVA: Gross Profit (Loss) up 421.2% year over year, Q3 2025 to Q3 2026 (favorable)
- **[high] `company_kpi_trend`:** AEVA: Product Revenue up 106.5% year over year, Q3 2025 to Q3 2026 (favorable)
<!-- STAGE5_END -->
