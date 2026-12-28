---
ticker: QMCO
name: "Quantum Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -70.71
quant_composite_score: 14.64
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
s5_d30: -8.03
s5_sv_pct: 50.02
s5_dtc: 3.53
s5_pc_vol: 0.08
s5_em_5d_pct: 14.98
s5_div: 0.181
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/ai_infra
- mcap/small
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 17407deb13d33bc3b622a44f8771e5f4e503cd0deda763beea7dd3839ebcdb5a
---

# Quantum Corporation (QMCO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -70.71 / 14.64 |
| Market Cap | $825.2M (Sweet Spot $2B-$80B: No) |
| Price | 20.86 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.071 / 0.821 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 1.2048 / 0.8019 / 1.502 |
| Primary 0.45d Spread / OI / DTE | 69.39% / 2 / 53 |
| 25d Skew Norm / 5d Delta | -0.0188 / 0.0989 |
| 25d Call Wing (Spread / OI) | 190.00% / 0.0 |
| 25d Put Wing (Spread / OI) | 145.68% / 2.0 |
| Risk Note |  | convexity_gate: spread 69.4%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 50, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[NTAP]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.03 | 50.02% | 3.53 | 0.0803 | 14.98% | 0.1806 | 0.0 |

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on QMCO surged to 33% of volume, well above its 20-day avg of 19%
- **[medium] `short_interest_spike`:** Short interest in QMCO rose 26% to 7.55M shares (34.6% of float, ~3.5 days to cover)
- **[medium] `analyst_target_divergence`:** Analyst mean target $29.33 was 40% above QMCO's recorded price of $20.86 (3 analysts)

### Active Narratives
- Eight Tech Firms Back US Push to Speed Post-Quantum Encryption After NSA Warning on AI Findings *(sent=0.25)*
- Anthropic Says Its AI Found a Theoretical Quantum Attack on Post-Quantum Encryption Standards *(sent=0.4)*
<!-- STAGE5_END -->
