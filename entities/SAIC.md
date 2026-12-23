---
ticker: SAIC
name: "Science Applications International Corporation"
pillar: DEFENSE
tier: NEUTRAL
net_score: 85.29
quant_composite_score: 92.65
market_cap: 6397605731.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 59.91
s5_dtc: 5.93
s5_pc_vol: 0.0
s5_em_5d_pct: 4.47
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/defense
- etf/jedi
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 4e2e75e5cd1ae4616fe796e207f4f44e315ccadc5d9ccc0eec144d27c66cf27f
---

# Science Applications International Corporation (SAIC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 85.29 / 92.65 |
| Market Cap | $6.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 152.44 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.107 / 0.030 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3443 / 0.5588 / 0.616 |
| Primary 0.45d Spread / OI / DTE | 54.55% / 4 / 58 |
| 25d Skew Norm / 5d Delta | 0.0790 / -0.0965 |
| 25d Call Wing (Spread / OI) | 89.66% / 11.0 |
| 25d Put Wing (Spread / OI) | 92.54% / 3.0 |
| Risk Note |  | convexity_gate: spread 54.5%; OI 4 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-03 (days: -20, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (1.43%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-14 / CALL |
| Triage / Kill Risk / Score Adj | FAIL / 52% / -8.0 |
| 10-K Corpus / Degraded | 13257 chars / No |
| Primary Risk | 98% Gov revenue concentration creates binary risk. CRs and budget delays can stall awards. Margin step-down in Q4 noted by CFO, contradicting 'healthy cash' spin. |
| Tribunal Summary | SAIC is a pure-play Gov contractor (98% rev). Bull trap risk stems from binary budget/CR exposure and high customer concentration. CFO guidance admits margin step-down in Q4, contradicting CEO's 'strong margin performance' spin. No dilution, but execution risk is high. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CACI]], [[LDOS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 59.91% | 5.93 | 0.0 | 4.47% | None | 0.0 |

### PRO Anomalies
- **[high] `mentions_3std_deviation`:** SAIC Mentions is significantly above, 4.0 standard deviations above baseline (current: 3.00, baseline: 1.25)
- **[medium] `company_kpi_trend`:** SAIC: Defense and Intelligence Adjusted Operating Income up 22.9% year over year, Q3 FY2026 to Q3 FY2027 (favorable)
- **[high] `company_kpi_trend`:** SAIC: Diluted EPS (GAAP) up 34.3% year over year, Q3 FY2026 to Q3 FY2027 (favorable)
<!-- STAGE5_END -->
