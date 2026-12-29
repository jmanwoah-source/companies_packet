---
ticker: QMCO
name: "Quantum Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -72.16
quant_composite_score: 13.92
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
s5_d30: -9.7
s5_sv_pct: 53.71
s5_dtc: 3.53
s5_pc_vol: 0.204
s5_em_5d_pct: 15.53
s5_div: 0.179
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/ai_infra
- mcap/small
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 146e46c85ef4857ad0e80152914ae7f5fbbc6b7bf16d794c67899960c78904d7
---

# Quantum Corporation (QMCO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -72.16 / 13.92 |
| Market Cap | $825.2M (Sweet Spot $2B-$80B: No) |
| Price | 20.86 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.046 / 0.821 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 1.1426 / 0.7783 / 1.468 |
| Primary 0.45d Spread / OI / DTE | 90.91% / 1 / 52 |
| 25d Skew Norm / 5d Delta | 0.1280 / 0.0544 |
| 25d Call Wing (Spread / OI) | 190.24% / 0.0 |
| 25d Put Wing (Spread / OI) | 140.00% / 0.0 |
| Risk Note |  | convexity_gate: spread 90.9%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 49, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[NTAP]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.7 | 53.71% | 3.53 | 0.2041 | 15.53% | 0.1792 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $29.33 was 44% above QMCO's recorded price of $20.24 (3 analysts)
- **[medium] `short_interest_spike`:** Short interest in QMCO rose 26% to 7.55M shares (34.6% of float, ~3.5 days to cover)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on QMCO surged to 33% of volume, well above its 20-day avg of 19%

### Active Narratives
- Eight Tech Firms Back US Push to Speed Post-Quantum Encryption After NSA Warning on AI Findings *(sent=0.25)*
- Anthropic Says Its AI Found a Theoretical Quantum Attack on Post-Quantum Encryption Standards *(sent=0.4)*
<!-- STAGE5_END -->
