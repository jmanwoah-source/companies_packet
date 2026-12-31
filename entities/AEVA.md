---
ticker: AEVA
name: "Aeva Technologies, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -78.42
quant_composite_score: 10.79
market_cap: 673800081.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 8.03
s5_sv_pct: 39.33
s5_dtc: 8.6
s5_pc_vol: 0.097
s5_em_5d_pct: 14.91
s5_div: 0.472
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 28605b34249e636f3978ccf2c90b491f6a7706f364c81f00a6308668b639f151
---

# Aeva Technologies, Inc. (AEVA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -78.42 / 10.79 |
| Market Cap | $673.8M (Sweet Spot $2B-$80B: No) |
| Price | 9.64 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.100 / 0.997 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.0367 / 0.9243 / 1.122 |
| Primary 0.45d Spread / OI / DTE | 72.73% / 0 / 50 |
| 25d Skew Norm / 5d Delta | -0.0174 / N/A |
| 25d Call Wing (Spread / OI) | 166.67% / 25.0 |
| 25d Put Wing (Spread / OI) | 120.00% / 21.0 |
| Risk Note |  | convexity_gate: spread 72.7%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-25 (days: 56, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[OUST]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.03 | 39.33% | 8.6 | 0.097 | 14.91% | 0.4725 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $24.60 was 163% above AEVA's recorded price of $9.32 (5 analysts)
- **[medium] `price_sentiment_divergence`:** AEVA price down 2.5% with lower than average volume (1.03M vs 1.30M average, 0.8x), weak move that may not be sustainable
- **[high] `company_kpi_trend`:** AEVA: Gross Profit (Loss) up 421.2% year over year, Q3 2025 to Q3 2026 (favorable)
<!-- STAGE5_END -->
