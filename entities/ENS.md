---
ticker: ENS
name: "EnerSys"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 59.02
quant_composite_score: 79.51
market_cap: 4731611488.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 54.37
s5_dtc: 5.8
s5_pc_vol: 0.333
s5_em_5d_pct: 5.43
s5_div: 0.389
s5_wc_mat: 0.945
s5_updated: "2026-12-25"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 9569c03e5feffaa9a3752fe9e9fb63879166e5d73e69f61a54ea43a431829ef3
---

# EnerSys (ENS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 59.02 / 79.51 |
| Market Cap | $4.73B (Sweet Spot $2B-$80B: Yes) |
| Price | 132.96 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.576 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.4731 / 0.3797 / 1.246 |
| Primary 0.45d Spread / OI / DTE | 37.24% / 6 / 57 |
| 25d Skew Norm / 5d Delta | 0.1201 / 0.0054 |
| 25d Call Wing (Spread / OI) | 83.46% / 0.0 |
| 25d Put Wing (Spread / OI) | 49.51% / 0.0 |
| Risk Note |  | convexity_gate: spread 37.2%; OI 6 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 39, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 54.37% | 5.8 | 0.3333 | 5.43% | 0.3889 | 0.945 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $231.98 was 74% above ENS's recorded price of $132.96 (4 analysts)
- **[medium] `sentisense_score_3std_deviation`:** ENS SentiSense Score is significantly below, 3.4 standard deviations below baseline (current: -18.64, baseline: 5.32)
- **[high] `volume_drop_anomaly`:** ENS shows unusual volume drop: 170.23K vs 550.78K average (0.3x normal), indicating decreased interest or consolidation phase

### SEC Item 1A Risk Diff (10-Q 2026-11-12, mat=0.945)
- [MODIFIED] Risk Factors in our 2026 Annual Report and our Quarterly Report on Form 10-Q for the period ended July 5, 2026, which could materially affect our business, financial condition or future results. We ma
<!-- STAGE5_END -->
