---
ticker: QMCO
name: "Quantum Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -61.1
quant_composite_score: 19.45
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
s5_d30: -1.46
s5_sv_pct: 43.42
s5_dtc: 5.18
s5_pc_vol: 0.276
s5_em_5d_pct: 15.74
s5_div: 0.28
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/ai_infra
- mcap/small
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 6ae6cbde474f3b20247750965dccfc0ef1bbf61428982d2b1f8ccfc127b9765d
---

# Quantum Corporation (QMCO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -61.10 / 19.45 |
| Market Cap | $755.5M (Sweet Spot $2B-$80B: No) |
| Price | 19.10 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.134 / 0.738 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 1.0947 / 0.9144 / 1.197 |
| Primary 0.45d Spread / OI / DTE | 111.11% / 0 / 58 |
| 25d Skew Norm / 5d Delta | -0.1177 / -0.1900 |
| 25d Call Wing (Spread / OI) | 192.98% / 0.0 |
| 25d Put Wing (Spread / OI) | 124.05% / 1.0 |
| Risk Note |  | convexity_gate: spread 111.1%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 55, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[NTAP]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -1.46 | 43.42% | 5.18 | 0.2756 | 15.74% | 0.2795 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $29.33 was 55% above QMCO's recorded price of $18.90 (3 analysts)
- **[medium] `price_sentiment_divergence`:** QMCO price down 7.2% with lower than average volume (1.36M vs 2.11M average, 0.6x), weak move that may not be sustainable
- **[medium] `analyst_called_it`:** QMCO rose 26.2% over the 5 sessions to Dec 18. Jacob Stephan at Lake Street raised its price target to $29 on Sep 14, 88 days before the move began. Of the 2 firms that published a price target on QMCO in the 90 days before the move, 1 had revised upward, 0 had revised downward and 1 left targets unchanged.

### Active Narratives
- Eight Tech Firms Back US Push to Speed Post-Quantum Encryption After NSA Warning on AI Findings *(sent=0.25)*
- Anthropic Says Its AI Found a Theoretical Quantum Attack on Post-Quantum Encryption Standards *(sent=0.4)*
<!-- STAGE5_END -->
