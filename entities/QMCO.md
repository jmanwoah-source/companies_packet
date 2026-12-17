---
ticker: QMCO
name: "Quantum Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -81.28
quant_composite_score: 9.36
market_cap: 598898930.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -14.58
s5_sv_pct: 36.28
s5_dtc: 5.18
s5_pc_vol: 0.17
s5_em_5d_pct: 18.28
s5_div: -0.353
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/ai_infra
- mcap/small
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 2ccd6984d8f898c7b5a0b2824dad2dcacc9569eec3d48c71ba2e60e0d4c29304
---

# Quantum Corporation (QMCO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -81.28 / 9.36 |
| Market Cap | $598.9M (Sweet Spot $2B-$80B: No) |
| Price | 15.14 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.084 / 1.049 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.0924 / 1.1442 / 0.955 |
| Primary 0.45d Spread / OI / DTE | 100.00% / 63 / 29 |
| 25d Skew Norm / 5d Delta | 0.0430 / N/A |
| 25d Call Wing (Spread / OI) | 85.71% / 142.0 |
| 25d Put Wing (Spread / OI) | 174.47% / 2.0 |
| Risk Note |  | convexity_gate: spread 100.0%; OI 63 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[NTAP]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.58 | 36.28% | 5.18 | 0.1698 | 18.28% | -0.3528 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $29.33 was 84% above QMCO's recorded price of $15.94 (3 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on QMCO surged to 25% of volume, well above its 20-day avg of 17%
- **[medium] `price_sentiment_divergence`:** QMCO price up 4.1% with lower than average volume (1.22M vs 1.95M average, 0.6x), weak move that may not be sustainable

### Active Narratives
- Eight Tech Firms Back US Push to Speed Post-Quantum Encryption After NSA Warning on AI Findings *(sent=0.25)*
- Anthropic Says Its AI Found a Theoretical Quantum Attack on Post-Quantum Encryption Standards *(sent=0.4)*
<!-- STAGE5_END -->
