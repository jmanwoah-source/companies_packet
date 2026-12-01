---
ticker: ENS
name: "EnerSys"
pillar: ENERGY_MATERIALS
tier: GOLDEN
net_score: 85.4
quant_composite_score: 92.7
market_cap: 4711682920.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -1.23
s5_sv_pct: 68.18
s5_dtc: 3.36
s5_pc_vol: 1.105
s5_em_5d_pct: 6.81
s5_div: null
s5_wc_mat: 0.945
s5_updated: "2026-11-29"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/golden
- gate/note_low_liq
- signal/filing_risk
wiki_state_hash: 017622c8d60b02df9d74ff46dd20b1dca2a354ece0a8a7d0179bb70d0fd3115d
---

# EnerSys (ENS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 85.40 / 92.70 |
| Market Cap | $4.71B (Sweet Spot $2B-$80B: Yes) |
| Price | 132.40 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.080 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4620 / 0.6515 / 0.709 |
| Primary 0.45d Spread / OI / DTE | 45.38% / 1 / 46 |
| 25d Skew Norm / 5d Delta | 0.0931 / N/A |
| 25d Call Wing (Spread / OI) | 82.76% / 0.0 |
| 25d Put Wing (Spread / OI) | 72.22% / 0.0 |
| Risk Note |  | convexity_gate: spread 45.4%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-11 (days: -19, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.02%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | No bull traps found. Strong financials (AltmanZ 4.51, P-F 8/9). Risks are macro (weather) and regulatory, not structural or operational failures. |
| Tribunal Summary | CALL thesis supported by fortress balance sheet and strong fundamentals. Primary risks are external (weather/climate) rather than internal operational failures. No dilution or customer concentration red flags. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -1.23 | 68.18% | 3.36 | 1.1053 | 6.81% | None | 0.945 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $231.98 sits 75% above current price $132.40 for ENS (4 analysts)
- **[medium] `price_sentiment_divergence`:** ENS price up 3.6% with significantly lower volume (272.66K vs 771.42K average, 0.4x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** ENS shows unusual volume drop: 272.66K vs 771.42K average (0.4x normal), indicating decreased interest or consolidation phase

### SEC Item 1A Risk Diff (10-Q 2026-11-12, mat=0.945)
- [MODIFIED] Risk Factors in our 2026 Annual Report and our Quarterly Report on Form 10-Q for the period ended July 5, 2026, which could materially affect our business, financial condition or future results. We ma
<!-- STAGE5_END -->
