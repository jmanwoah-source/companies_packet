---
ticker: ENS
name: "EnerSys"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 78.82
quant_composite_score: 89.41
market_cap: 4721291336.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 10.44
s5_sv_pct: 56.35
s5_dtc: 4.46
s5_pc_vol: 0.143
s5_em_5d_pct: 5.84
s5_div: 0.509
s5_wc_mat: 0.945
s5_updated: "2026-12-18"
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
wiki_state_hash: b64d965e195a28dc0029f160a0a77f92e0b9b2b18aa7d5cfdfc2b970a55977de
---

# EnerSys (ENS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 78.82 / 89.41 |
| Market Cap | $4.72B (Sweet Spot $2B-$80B: Yes) |
| Price | 132.67 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.933 / 0.026 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3933 / 0.5197 / 0.757 |
| Primary 0.45d Spread / OI / DTE | 50.00% / 94 / 28 |
| 25d Skew Norm / 5d Delta | 0.1147 / N/A |
| 25d Call Wing (Spread / OI) | 81.48% / 34.0 |
| 25d Put Wing (Spread / OI) | 95.15% / 55.0 |
| Risk Note |  | convexity_gate: spread 50.0%; OI 94 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 47, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.44 | 56.35% | 4.46 | 0.1429 | 5.84% | 0.5091 | 0.945 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $231.98 was 70% above ENS's recorded price of $135.86 (4 analysts)
- **[medium] `price_sentiment_divergence`:** ENS price up 3.3% with significantly lower volume (0 vs 541.41K average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** ENS sentiment reads bullish (0.25) while the share price fell 2.3% on Dec 14

### SEC Item 1A Risk Diff (10-Q 2026-11-12, mat=0.945)
- [MODIFIED] Risk Factors in our 2026 Annual Report and our Quarterly Report on Form 10-Q for the period ended July 5, 2026, which could materially affect our business, financial condition or future results. We ma
<!-- STAGE5_END -->
