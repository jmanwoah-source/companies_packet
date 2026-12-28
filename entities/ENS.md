---
ticker: ENS
name: "EnerSys"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 62.61
quant_composite_score: 81.31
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
s5_d30: 0.0
s5_sv_pct: 54.37
s5_dtc: 5.8
s5_pc_vol: 0.333
s5_em_5d_pct: 5.43
s5_div: null
s5_wc_mat: 0.945
s5_updated: "2026-12-28"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: cf6f35b31cd730309c3b4b86cafc6101bf465b73b9673f19252b1f7928c05c78
---

# EnerSys (ENS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 62.61 / 81.31 |
| Market Cap | $4.73B (Sweet Spot $2B-$80B: Yes) |
| Price | 132.96 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.625 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.5033 / 0.3798 / 1.325 |
| Primary 0.45d Spread / OI / DTE | 20.00% / 0 / 53 |
| 25d Skew Norm / 5d Delta | 0.0797 / -0.0248 |
| 25d Call Wing (Spread / OI) | 52.35% / 0.0 |
| 25d Put Wing (Spread / OI) | 58.82% / 0.0 |
| Risk Note |  | convexity_gate: spread 20.0%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 37, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 54.37% | 5.8 | 0.3333 | 5.43% | None | 0.945 |

### PRO Anomalies
- **[medium] `sentisense_score_3std_deviation`:** ENS SentiSense Score is significantly below, 3.2 standard deviations below baseline (current: -18.64, baseline: 4.98)
- **[medium] `analyst_target_divergence`:** Analyst mean target $231.98 was 74% above ENS's recorded price of $132.96 (4 analysts)
- **[medium] `sentisense_score_3std_deviation`:** ENS SentiSense Score is significantly below, 3.4 standard deviations below baseline (current: -18.64, baseline: 5.32)

### SEC Item 1A Risk Diff (10-Q 2026-11-12, mat=0.945)
- [MODIFIED] Risk Factors in our 2026 Annual Report and our Quarterly Report on Form 10-Q for the period ended July 5, 2026, which could materially affect our business, financial condition or future results. We ma
<!-- STAGE5_END -->
