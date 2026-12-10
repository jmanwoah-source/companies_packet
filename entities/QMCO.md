---
ticker: QMCO
name: "Quantum Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -82.04
quant_composite_score: 8.98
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
s5_d30: -7.11
s5_sv_pct: 41.88
s5_dtc: 5.18
s5_pc_vol: 0.134
s5_em_5d_pct: 14.64
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-10"
tags:
- pillar/ai_infra
- mcap/small
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 0fa85a7df2e709a04bda5a481e49ce01e822daea3f5687594e31a2221ce3fe36
---

# Quantum Corporation (QMCO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -82.04 / 8.98 |
| Market Cap | $545.9M (Sweet Spot $2B-$80B: No) |
| Price | 13.80 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.056 / 1.041 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.2156 / 1.2121 / 1.003 |
| Primary 0.45d Spread / OI / DTE | 125.00% / 2 / 36 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 173.77% / 0.0 |
| Risk Note |  | convexity_gate: spread 125.0%; OI 2 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[NTAP]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -7.11 | 41.88% | 5.18 | 0.1343 | 14.64% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $29.33 was 89% above QMCO's recorded price of $15.47 (3 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on QMCO surged to 71% of volume, well above its 20-day avg of 16%
- **[medium] `price_sentiment_divergence`:** QMCO price up 4.8% with significantly lower volume (0 vs 1.29M average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Eight Tech Firms Back US Push to Speed Post-Quantum Encryption After NSA Warning on AI Findings *(sent=0.25)*
- Anthropic Says Its AI Found a Theoretical Quantum Attack on Post-Quantum Encryption Standards *(sent=0.4)*
<!-- STAGE5_END -->
