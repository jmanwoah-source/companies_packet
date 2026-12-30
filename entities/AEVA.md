---
ticker: AEVA
name: "Aeva Technologies, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -78.91
quant_composite_score: 10.55
market_cap: 673800081.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -5.53
s5_sv_pct: 43.19
s5_dtc: 8.6
s5_pc_vol: 0.404
s5_em_5d_pct: 13.54
s5_div: 0.472
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 562095510a39b74a75cce81eb34427c2cbd4ceb83e7e44ec18dfc965d5ec3c9c
---

# Aeva Technologies, Inc. (AEVA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -78.91 / 10.55 |
| Market Cap | $673.8M (Sweet Spot $2B-$80B: No) |
| Price | 9.64 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.127 / 1.036 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.0884 / 1.0047 / 1.083 |
| Primary 0.45d Spread / OI / DTE | 52.63% / 151 / 51 |
| 25d Skew Norm / 5d Delta | -0.0633 / -0.1094 |
| 25d Call Wing (Spread / OI) | 177.78% / 25.0 |
| 25d Put Wing (Spread / OI) | 107.69% / 16.0 |
| Risk Note |  | convexity_gate: spread 52.6% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-25 (days: 57, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[OUST]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.53 | 43.19% | 8.6 | 0.4038 | 13.54% | 0.4725 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $24.60 was 157% above AEVA's recorded price of $9.56 (5 analysts)
- **[high] `company_kpi_trend`:** AEVA: Gross Profit (Loss) up 421.2% year over year, Q3 2025 to Q3 2026 (favorable)
- **[high] `company_kpi_trend`:** AEVA: Product Revenue up 106.5% year over year, Q3 2025 to Q3 2026 (favorable)
<!-- STAGE5_END -->
