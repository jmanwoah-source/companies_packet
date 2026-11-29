---
ticker: ENS
name: "EnerSys"
pillar: ENERGY_MATERIALS
tier: EMERGING_EDGE
net_score: 75.77
quant_composite_score: 87.88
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
- tier/emerging_edge
- gate/note_low_liq
- signal/filing_risk
wiki_state_hash: bae15c98c39b2bec9829f441daa03b7482ac7116d5a0af8cc94704921c7177da
---

# EnerSys (ENS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 75.77 / 87.88 |
| Market Cap | $4.71B (Sweet Spot $2B-$80B: Yes) |
| Price | 132.40 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.890 / 0.048 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4725 / 0.6515 / 0.725 |
| Primary 0.45d Spread / OI / DTE | 41.56% / 1 / 48 |
| 25d Skew Norm / 5d Delta | 0.1642 / N/A |
| 25d Call Wing (Spread / OI) | 96.55% / 0.0 |
| 25d Put Wing (Spread / OI) | 65.31% / 0.0 |
| Risk Note |  | convexity_gate: spread 41.6%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-11 (days: -17, tag: CLEAN_WINDOW)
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
