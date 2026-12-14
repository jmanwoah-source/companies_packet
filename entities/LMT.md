---
ticker: LMT
name: "Lockheed Martin Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 50.74
quant_composite_score: 75.37
market_cap: 140991371978.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 63.73
s5_sv_pct: 57.61
s5_dtc: 2.57
s5_pc_vol: 1.246
s5_em_5d_pct: 3.78
s5_div: -0.363
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: f7d2ed537fb80eff1b33bfeec5948c787718c5e8366bdafc5236641619f25b05
---

# Lockheed Martin Corporation (LMT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 50.74 / 75.37 |
| Market Cap | $140.99B (Sweet Spot $2B-$80B: No) |
| Price | 610.34 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.708 / 0.233 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2626 / 0.2311 / 1.136 |
| Primary 0.45d Spread / OI / DTE | 24.75% / 380 / 32 |
| 25d Skew Norm / 5d Delta | 0.1158 / 0.0325 |
| 25d Call Wing (Spread / OI) | 39.37% / 30.0 |
| 25d Put Wing (Spread / OI) | 39.49% / 175.0 |
| Risk Note |  | convexity_gate: spread 24.7% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (7.68%), QTUM (1.67%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 10% / +5.0 |
| 10-K Corpus / Degraded | 14706 chars / No |
| Primary Risk | No evidence found. Strong backlog, raised guidance, fortress balance sheet, no dilution. |
| Tribunal Summary | Strong bull case: Record backlog $292B, raised FY guidance, F-35 upside. No dilution, churn, or margin compression. Geopolitical tailwinds support durability. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[GD]], [[HII]], [[NOC]], [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 63.73 | 57.61% | 2.57 | 1.2455 | 3.78% | -0.3629 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** LMT sentiment reads bullish (0.71) while the share price fell 0.6% on Dec 10
- **[high] `short_volume_ratio_spike`:** Short selling pressure on LMT surged to 174% of volume, well above its 20-day avg of 21%
- **[medium] `sentiment_price_divergence`:** LMT sentiment reads bullish (0.54) while the share price fell 0.5% on Dec 8
<!-- STAGE5_END -->
