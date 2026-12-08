---
ticker: QMCO
name: "Quantum Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -78.55
quant_composite_score: 10.72
market_cap: 545892023.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -23.09
s5_sv_pct: 48.64
s5_dtc: 3.27
s5_pc_vol: 0.035
s5_em_5d_pct: 17.39
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-08"
tags:
- pillar/ai_infra
- mcap/small
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 0b700ba45b709b47b62ab6adc08fe2141f3624592fb2908d6aa332108f3b7ebf
---

# Quantum Corporation (QMCO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -78.55 / 10.72 |
| Market Cap | $545.9M (Sweet Spot $2B-$80B: No) |
| Price | 13.80 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.128 / 1.029 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.2580 / 1.3208 / 0.952 |
| Primary 0.45d Spread / OI / DTE | 150.00% / 1 / 38 |
| 25d Skew Norm / 5d Delta | -0.0068 / -0.3123 |
| 25d Call Wing (Spread / OI) | 178.38% / 0.0 |
| 25d Put Wing (Spread / OI) | 192.00% / 0.0 |
| Risk Note |  | convexity_gate: spread 150.0%; OI 1 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[NTAP]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -23.09 | 48.64% | 3.27 | 0.0345 | 17.39% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $29.33 was 112% above QMCO's recorded price of $13.79 (3 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on QMCO surged to 127% of volume, well above its 20-day avg of 17%
- **[high] `mentions_3std_deviation`:** QMCO Mentions is significantly above, 9.2 standard deviations above baseline (current: 92.00, baseline: 13.52)

### Active Narratives
- Eight Tech Firms Back US Push to Speed Post-Quantum Encryption After NSA Warning on AI Findings *(sent=0.25)*
- Anthropic Says Its AI Found a Theoretical Quantum Attack on Post-Quantum Encryption Standards *(sent=0.4)*
<!-- STAGE5_END -->
