---
ticker: ENS
name: "EnerSys"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 68.97
quant_composite_score: 84.48
market_cap: 4882143352.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 64.2
s5_dtc: 3.36
s5_pc_vol: 4.583
s5_em_5d_pct: 6.53
s5_div: -0.026
s5_wc_mat: 0.945
s5_updated: "2026-12-08"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 6ad4d44145260c70ca59338ac23a16babaabf8c0c5d336a546ddc6a9659e0724
---

# EnerSys (ENS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 68.97 / 84.48 |
| Market Cap | $4.88B (Sweet Spot $2B-$80B: Yes) |
| Price | 137.19 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.776 / 0.056 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4452 / 0.4888 / 0.911 |
| Primary 0.45d Spread / OI / DTE | 35.51% / 94 / 38 |
| 25d Skew Norm / 5d Delta | 0.1193 / 0.0264 |
| 25d Call Wing (Spread / OI) | 56.60% / 17.0 |
| 25d Put Wing (Spread / OI) | 73.50% / 5.0 |
| Risk Note |  | convexity_gate: spread 35.5%; OI 94 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 57, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 64.2% | 3.36 | 4.5833 | 6.53% | -0.0257 | 0.945 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $231.98 was 75% above ENS's recorded price of $132.39 (4 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ENS surged to 252% of volume, well above its 20-day avg of 23%
- **[medium] `options_pc_ratio_extreme`:** ENS put/call volume ratio reached the 97th percentile of its 1-year range (4.58): put activity is unusually heavy relative to this stock's own history.

### SEC Item 1A Risk Diff (10-Q 2026-11-12, mat=0.945)
- [MODIFIED] Risk Factors in our 2026 Annual Report and our Quarterly Report on Form 10-Q for the period ended July 5, 2026, which could materially affect our business, financial condition or future results. We ma
<!-- STAGE5_END -->
