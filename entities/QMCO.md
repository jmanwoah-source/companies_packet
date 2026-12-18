---
ticker: QMCO
name: "Quantum Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -81.11
quant_composite_score: 9.44
market_cap: 598898930.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 1.96
s5_sv_pct: 52.59
s5_dtc: 5.18
s5_pc_vol: 1.171
s5_em_5d_pct: 17.46
s5_div: -0.021
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/ai_infra
- mcap/small
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 3d865e31f45248b15252c72216efab8f61283dd4868eccdfff473a7c91003cdb
---

# Quantum Corporation (QMCO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -81.11 / 9.44 |
| Market Cap | $598.9M (Sweet Spot $2B-$80B: No) |
| Price | 15.14 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.059 / 1.020 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.2110 / 1.2610 / 0.960 |
| Primary 0.45d Spread / OI / DTE | 63.64% / 89 / 28 |
| 25d Skew Norm / 5d Delta | 0.0723 / N/A |
| 25d Call Wing (Spread / OI) | 169.23% / 146.0 |
| 25d Put Wing (Spread / OI) | 140.00% / 2.0 |
| Risk Note |  | convexity_gate: spread 63.6%; OI 89 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 60, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[NTAP]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.96 | 52.59% | 5.18 | 1.171 | 17.46% | -0.0209 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $29.33 was 56% above QMCO's recorded price of $18.71 (3 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on QMCO surged to 29% of volume, well above its 20-day avg of 17%
- **[medium] `price_sentiment_divergence`:** QMCO price up 17.4% with significantly lower volume (0 vs 1.99M average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Eight Tech Firms Back US Push to Speed Post-Quantum Encryption After NSA Warning on AI Findings *(sent=0.25)*
- Anthropic Says Its AI Found a Theoretical Quantum Attack on Post-Quantum Encryption Standards *(sent=0.4)*
<!-- STAGE5_END -->
