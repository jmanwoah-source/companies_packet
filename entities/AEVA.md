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
s5_sv_pct: 45.52
s5_dtc: 8.6
s5_pc_vol: 0.072
s5_em_5d_pct: 13.68
s5_div: 0.472
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: e4bab63897ca936e5eab8b8b5bfbb70f045685a9dc1d48466a2cb3a2d126bd4b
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
| IV 45d / RV 20d / Vol Ratio | 0.8786 / 1.0719 / 0.820 |
| Primary 0.45d Spread / OI / DTE | 83.87% / 125 / 53 |
| 25d Skew Norm / 5d Delta | 0.0079 / -0.0971 |
| 25d Call Wing (Spread / OI) | 155.56% / 25.0 |
| 25d Put Wing (Spread / OI) | 136.00% / 15.0 |
| Risk Note |  | convexity_gate: spread 83.9% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-25 (days: 59, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[OUST]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 45.52% | 8.6 | 0.0725 | 13.68% | 0.4725 | 0.0 |

### PRO Anomalies
- **[high] `company_kpi_trend`:** AEVA: Gross Profit (Loss) up 421.2% year over year, Q3 2025 to Q3 2026 (favorable)
- **[high] `company_kpi_trend`:** AEVA: Product Revenue up 106.5% year over year, Q3 2025 to Q3 2026 (favorable)
- **[high] `company_kpi_trend`:** AEVA: Professional Service Revenue up 68.1% year over year, Q3 2025 to Q3 2026 (favorable)
<!-- STAGE5_END -->
