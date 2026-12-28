---
ticker: LITE
name: "Lumentum Holdings Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 54.56
quant_composite_score: 77.28
market_cap: 57342791670.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 10.74
s5_sv_pct: 51.16
s5_dtc: 1.8
s5_pc_vol: 0.708
s5_em_5d_pct: 8.39
s5_div: 0.058
s5_wc_mat: 0.735
s5_updated: "2026-12-28"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/normal
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: dec2f3196448797bdb1d0241f6e8a23b8987723adbbd1e3d95853945af83398a
---

# Lumentum Holdings Inc. (LITE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 54.56 / 77.28 |
| Market Cap | $57.34B (Sweet Spot $2B-$80B: Yes) |
| Price | 632.33 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.844 / 0.324 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7071 / 0.7947 / 0.890 |
| Primary 0.45d Spread / OI / DTE | 8.27% / 70 / 53 |
| 25d Skew Norm / 5d Delta | 0.0611 / -0.0618 |
| 25d Call Wing (Spread / OI) | 57.08% / 47.0 |
| 25d Put Wing (Spread / OI) | 53.76% / 133.0 |
| Risk Note |  | convexity_gate: OI 70 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 36, tag: CLEAN_WINDOW)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-07T13:34Z / CALL |
| Triage / Kill Risk / Score Adj | N/A / 35% / N/A |
| 10-K Corpus / Degraded | 5340 chars / No |
| Primary Risk | The primary structural risk is the $1.55B convertible debt overhang and $2.35B purchase obligations, but the 31.58% YoY share count growth is classified as accretive funding (psfv_carveout=true) rather than a death spiral, leaving the thesis contested but not dead. |
| Tribunal Summary | Lumentum faces a significant capital structure risk with $1.55B in convertible notes and $2.35B in purchase obligations, creating a heavy fixed-cost burden if revenue growth stalls. However, the 31.58% YoY share count increase is not a dilution spiral; it is flagged as accretive funding for hyper-growth (PSFV 0.82), suggesting the equity issuance is supporting a capex ramp rather than masking insolvency. With an Altman Z-score of 5.43 and a 99-quarter runway, the balance sheet is fortress-grade, negating the typical 'dilution + debt' kill vector. The absence of specific customer concentration  |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[AAOI]], [[COHR]], [[MRVL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.74 | 51.16% | 1.8 | 0.7075 | 8.39% | 0.0582 | 0.735 |

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on LITE surged to 34% of volume, well above its 20-day avg of 18%
- **[medium] `analyst_target_divergence`:** Analyst mean target $1027.07 was 62% above LITE's recorded price of $632.33 (25 analysts)
- **[medium] `sentiment_price_divergence`:** LITE sentiment reads bullish (0.31) while the share price fell 1.8% on Dec 24

### SEC Item 1A Risk Diff (10-Q 2026-11-03, mat=0.735)
- [MODIFIED] Our business, financial condition and results of operations are subject to a number of trends, risks and uncertainties. We review and, where applicable, update our risk factors each quarter. There hav
- [MODIFIED] New or expanded FCC restrictions could adversely affect our business and results of operations. The Federal Communications Commission (“FCC”) maintains a “Covered List” of communications equipment and
<!-- STAGE5_END -->
