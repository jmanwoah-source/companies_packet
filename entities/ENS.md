---
ticker: ENS
name: "EnerSys"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 83.51
quant_composite_score: 91.76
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
s5_d30: 4.01
s5_sv_pct: 63.83
s5_dtc: 4.46
s5_pc_vol: 0.444
s5_em_5d_pct: 6.26
s5_div: 0.397
s5_wc_mat: 0.945
s5_updated: "2026-12-14"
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
wiki_state_hash: 7106899e80910a0b14fadffb3e92142ba2412e04a3c6262065fc457f9be4e757
---

# EnerSys (ENS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 83.51 / 91.76 |
| Market Cap | $4.72B (Sweet Spot $2B-$80B: Yes) |
| Price | 132.67 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.050 / 0.026 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4586 / 0.5164 / 0.888 |
| Primary 0.45d Spread / OI / DTE | 30.30% / 100 / 32 |
| 25d Skew Norm / 5d Delta | 0.1193 / -0.0703 |
| 25d Call Wing (Spread / OI) | 117.81% / 30.0 |
| 25d Put Wing (Spread / OI) | 81.60% / 6.0 |
| Risk Note |  | convexity_gate: spread 30.3% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 51, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 63.83% | 4.46 | 0.4444 | 6.26% | 0.3967 | 0.945 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** ENS sentiment reads bearish (-0.67) while the share price rose 1.6% on Dec 11
- **[medium] `analyst_target_divergence`:** Analyst mean target $231.98 was 74% above ENS's recorded price of $132.67 (4 analysts)
- **[medium] `sentiment_price_divergence`:** ENS sentiment reads bullish (1.00) while the share price fell 5.0% on Dec 10

### SEC Item 1A Risk Diff (10-Q 2026-11-12, mat=0.945)
- [MODIFIED] Risk Factors in our 2026 Annual Report and our Quarterly Report on Form 10-Q for the period ended July 5, 2026, which could materially affect our business, financial condition or future results. We ma
<!-- STAGE5_END -->
