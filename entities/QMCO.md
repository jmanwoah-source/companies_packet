---
ticker: QMCO
name: "Quantum Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -67.33
quant_composite_score: 16.34
market_cap: 755546206.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -24.89
s5_sv_pct: 52.54
s5_dtc: 5.18
s5_pc_vol: 0.049
s5_em_5d_pct: 14.09
s5_div: 0.27
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/ai_infra
- mcap/small
- tier/neutral
- gate/note_low_liq
wiki_state_hash: b88cfbd341dccfbc657d65f0bbc3c32700e29484b3402453344906247ab55994
---

# Quantum Corporation (QMCO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -67.33 / 16.34 |
| Market Cap | $755.5M (Sweet Spot $2B-$80B: No) |
| Price | 19.10 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.070 / 0.764 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 1.0074 / 0.8092 / 1.245 |
| Primary 0.45d Spread / OI / DTE | 128.89% / 1 / 57 |
| 25d Skew Norm / 5d Delta | 0.0736 / 0.0013 |
| 25d Call Wing (Spread / OI) | 190.00% / 0.0 |
| 25d Put Wing (Spread / OI) | 107.69% / 2.0 |
| Risk Note |  | convexity_gate: spread 128.9%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 54, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[NTAP]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -24.89 | 52.54% | 5.18 | 0.0485 | 14.09% | 0.2696 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $29.33 was 49% above QMCO's recorded price of $19.57 (3 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on QMCO surged to 33% of volume, well above its 20-day avg of 18%
- **[medium] `price_sentiment_divergence`:** QMCO price up 3.5% with lower than average volume (1.10M vs 2.11M average, 0.5x), weak move that may not be sustainable

### Active Narratives
- Eight Tech Firms Back US Push to Speed Post-Quantum Encryption After NSA Warning on AI Findings *(sent=0.25)*
- Anthropic Says Its AI Found a Theoretical Quantum Attack on Post-Quantum Encryption Standards *(sent=0.4)*
<!-- STAGE5_END -->
