---
ticker: ENS
name: "EnerSys"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 83.82
quant_composite_score: 91.91
market_cap: 4721291336.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 68.74
s5_dtc: 4.46
s5_pc_vol: 0.686
s5_em_5d_pct: 6.05
s5_div: 0.519
s5_wc_mat: 0.945
s5_updated: "2026-12-16"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 5307a5eddad8789287581a12d3e7793479962b3a203dcdb707f9cf6f3c3d5957
---

# EnerSys (ENS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 83.82 / 91.91 |
| Market Cap | $4.72B (Sweet Spot $2B-$80B: Yes) |
| Price | 132.67 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.116 / 0.084 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3950 / 0.5011 / 0.788 |
| Primary 0.45d Spread / OI / DTE | 47.83% / 101 / 30 |
| 25d Skew Norm / 5d Delta | 0.1428 / 0.0359 |
| 25d Call Wing (Spread / OI) | 126.76% / 32.0 |
| 25d Put Wing (Spread / OI) | 154.55% / 6.0 |
| Risk Note |  | convexity_gate: spread 47.8% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 49, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 68.74% | 4.46 | 0.6863 | 6.05% | 0.5186 | 0.945 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $231.98 was 79% above ENS's recorded price of $129.07 (4 analysts)
- **[medium] `sentiment_price_divergence`:** ENS sentiment reads bullish (0.25) while the share price fell 2.3% on Dec 14
- **[medium] `sentiment_price_divergence`:** ENS sentiment reads bullish (0.50) while the share price fell 2.3% on Dec 14

### SEC Item 1A Risk Diff (10-Q 2026-11-12, mat=0.945)
- [MODIFIED] Risk Factors in our 2026 Annual Report and our Quarterly Report on Form 10-Q for the period ended July 5, 2026, which could materially affect our business, financial condition or future results. We ma
<!-- STAGE5_END -->
