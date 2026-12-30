---
ticker: QMCO
name: "Quantum Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -67.7
quant_composite_score: 16.15
market_cap: 825167218.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -38.63
s5_sv_pct: 60.16
s5_dtc: 3.53
s5_pc_vol: 0.067
s5_em_5d_pct: 15.05
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/ai_infra
- mcap/small
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 0645661e9adb0b2dd3c3d41dc9fee7a45f6b3433f43467a4bda46cd97ee03f27
---

# Quantum Corporation (QMCO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -67.70 / 16.15 |
| Market Cap | $825.2M (Sweet Spot $2B-$80B: No) |
| Price | 20.86 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.097 / 0.797 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 1.1219 / 0.8113 / 1.383 |
| Primary 0.45d Spread / OI / DTE | 98.99% / 0 / 51 |
| 25d Skew Norm / 5d Delta | -0.0718 / -0.1454 |
| 25d Call Wing (Spread / OI) | 133.33% / 0.0 |
| 25d Put Wing (Spread / OI) | 133.33% / 0.0 |
| Risk Note |  | convexity_gate: spread 99.0%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 48, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[NTAP]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -38.63 | 60.16% | 3.53 | 0.0671 | 15.05% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $29.33 was 32% above QMCO's recorded price of $22.10 (3 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on QMCO surged to 30% of volume, well above its 20-day avg of 20%
- **[medium] `short_interest_spike`:** Short interest in QMCO rose 26% to 7.55M shares (34.6% of float, ~3.5 days to cover)

### Active Narratives
- Eight Tech Firms Back US Push to Speed Post-Quantum Encryption After NSA Warning on AI Findings *(sent=0.25)*
- Anthropic Says Its AI Found a Theoretical Quantum Attack on Post-Quantum Encryption Standards *(sent=0.4)*
<!-- STAGE5_END -->
