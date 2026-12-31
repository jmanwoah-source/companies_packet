---
ticker: ENS
name: "EnerSys"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 68.06
quant_composite_score: 84.03
market_cap: 4731611488.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 4.01
s5_sv_pct: 61.14
s5_dtc: 5.8
s5_pc_vol: 6.75
s5_em_5d_pct: 5.64
s5_div: null
s5_wc_mat: 0.945
s5_updated: "2026-12-31"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: a5974e111a2e38f17a7f2abf04f6339c3e58c3ac075e31bf2e02c6fd0c249d85
---

# EnerSys (ENS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 68.06 / 84.03 |
| Market Cap | $4.73B (Sweet Spot $2B-$80B: Yes) |
| Price | 132.96 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.706 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.5112 / 0.3593 / 1.423 |
| Primary 0.45d Spread / OI / DTE | 26.57% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.0937 / N/A |
| 25d Call Wing (Spread / OI) | 71.30% / 3.0 |
| 25d Put Wing (Spread / OI) | 71.90% / 3.0 |
| Risk Note |  | convexity_gate: spread 26.6%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 34, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 61.14% | 5.8 | 6.75 | 5.64% | None | 0.945 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $231.98 was 83% above ENS's recorded price of $126.60 (4 analysts)
- **[medium] `options_pc_ratio_extreme`:** ENS put/call volume ratio reached the 97th percentile of its 1-year range (6.75): put activity is unusually heavy relative to this stock's own history.
- **[medium] `sentiment_price_divergence`:** ENS sentiment reads bullish (1.00) while the share price fell 1.2% on Dec 29

### SEC Item 1A Risk Diff (10-Q 2026-11-12, mat=0.945)
- [MODIFIED] Risk Factors in our 2026 Annual Report and our Quarterly Report on Form 10-Q for the period ended July 5, 2026, which could materially affect our business, financial condition or future results. We ma
<!-- STAGE5_END -->
