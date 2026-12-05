---
ticker: QMCO
name: "Quantum Corporation"
pillar: AI_INFRA
tier: MIRAGE_SHORT
net_score: -74.7
quant_composite_score: 12.65
market_cap: 545892023.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "CLEAN_SHORT"
s5_d30: -1.27
s5_sv_pct: 26.7
s5_dtc: 3.27
s5_pc_vol: 0.976
s5_em_5d_pct: 15.33
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/ai_infra
- mcap/small
- tier/mirage_short
- gate/note_convexity
- action/clean_short
wiki_state_hash: 71a819d314a19852db24d7c57f5402c2431071533439f2ad76ac63845d480fb7
---

# Quantum Corporation (QMCO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -74.70 / 12.65 |
| Market Cap | $545.9M (Sweet Spot $2B-$80B: No) |
| Price | 13.80 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.058 / 0.879 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 8347 chars / No |
| Primary Risk | No bear traps. Deep distress (Z=-9.19) and mixed fundamentals support PUT. No hidden liquidity or turnaround catalysts in 10-K. |
| Tribunal Summary | High mention anomaly (92 mentions) and analyst target divergence ($29.33 vs $13.96) suggest potential short squeeze or retail frenzy. However, fundamental distress (Z=-9.19) outweighs sentiment for 30-60 DTE. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `CLEAN_SHORT` | **Signal Hubs:** [[HUB_SIGNAL_CLEAN_SHORT]]
- **Sympathy Peers:** [[NTAP]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -1.27 | 26.7% | 3.27 | 0.9758 | 15.33% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $29.33 was 110% above QMCO's $13.96 price on Dec 4 (3 analysts)
- **[high] `mentions_3std_deviation`:** QMCO Mentions is significantly above, 9.2 standard deviations above baseline (current: 92.00, baseline: 13.52)
- **[high] `mention_anomaly`:** QMCO experiencing extreme mention volume spike: 92 mentions (4.6σ above its recent baseline)
<!-- STAGE5_END -->
