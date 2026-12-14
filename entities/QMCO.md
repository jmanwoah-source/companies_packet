---
ticker: QMCO
name: "Quantum Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -76.36
quant_composite_score: 11.82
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
s5_d30: -2.21
s5_sv_pct: 53.71
s5_dtc: 5.18
s5_pc_vol: 0.153
s5_em_5d_pct: 15.67
s5_div: -0.356
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/ai_infra
- mcap/small
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 4c90f535dddd413ada5f918d1b931dba24ee68288eced9a1d825608d4f52b28e
---

# Quantum Corporation (QMCO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -76.36 / 11.82 |
| Market Cap | $598.9M (Sweet Spot $2B-$80B: No) |
| Price | 15.14 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.140 / 0.994 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.3657 / 1.2125 / 1.126 |
| Primary 0.45d Spread / OI / DTE | 123.29% / 1 / 32 |
| 25d Skew Norm / 5d Delta | -0.1147 / -0.1079 |
| 25d Call Wing (Spread / OI) | 113.51% / 46.0 |
| 25d Put Wing (Spread / OI) | 37.84% / 1.0 |
| Risk Note |  | convexity_gate: spread 123.3%; OI 1 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[NTAP]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -2.21 | 53.71% | 5.18 | 0.1531 | 15.67% | -0.3559 | 0.0 |

### PRO Anomalies
- **[high] `volume_spike_anomaly`:** QMCO shows unusual volume spike: 6.90M vs 1.83M average (3.8x normal), indicating increased interest or potential news catalyst
- **[medium] `analyst_target_divergence`:** Analyst mean target $29.33 was 93% above QMCO's recorded price of $15.14 (3 analysts)
- **[medium] `volume_spike_anomaly`:** QMCO shows unusual volume spike: 3.31M vs 1.44M average (2.3x normal), indicating increased interest or potential news catalyst

### Active Narratives
- Eight Tech Firms Back US Push to Speed Post-Quantum Encryption After NSA Warning on AI Findings *(sent=0.25)*
- Anthropic Says Its AI Found a Theoretical Quantum Attack on Post-Quantum Encryption Standards *(sent=0.4)*
<!-- STAGE5_END -->
