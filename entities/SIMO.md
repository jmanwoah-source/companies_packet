---
ticker: SIMO
name: "Silicon Motion Technology Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 62.24
quant_composite_score: 81.12
market_cap: 5449384455.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 10.81
s5_sv_pct: 54.91
s5_dtc: 1.22
s5_pc_vol: 0.232
s5_em_5d_pct: 10.31
s5_div: 0.388
s5_wc_mat: null
s5_updated: "2026-12-18"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 418144412b7f50913a47d2fc733da1c575da60e838c27acbb6c4e721e49d50cb
---

# Silicon Motion Technology Corporation (SIMO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 62.24 / 81.12 |
| Market Cap | $5.45B (Sweet Spot $2B-$80B: Yes) |
| Price | 162.40 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.840 / 0.221 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7893 / 1.1690 / 0.675 |
| Primary 0.45d Spread / OI / DTE | 40.28% / 0 / 60 |
| 25d Skew Norm / 5d Delta | 0.0726 / -0.0955 |
| 25d Call Wing (Spread / OI) | 46.99% / 3.0 |
| 25d Put Wing (Spread / OI) | 59.57% / 0.0 |
| Risk Note |  | convexity_gate: spread 40.3%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | FAIL / 60% / -8.0 |
| 10-K Corpus / Degraded | 5115 chars / No |
| Primary Risk | Transcript lacks all operational data (guidance/Q&A), rendering it useless for 30-60 DTE thesis validation. High analyst target divergence (+128%) creates severe valuation trap risk. |
| Tribunal Summary | Transcript is empty of substance (no Q&A/guidance). Bullish thesis relies on external analyst divergence (+128% target) rather than internal fundamentals. High risk of mean reversion if no catalyst emerges. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.81 | 54.91% | 1.22 | 0.2315 | 10.31% | 0.3877 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $361.27 was 117% above SIMO's recorded price of $166.29 (11 analysts)
- **[medium] `price_sentiment_divergence`:** SIMO price up 6.3% with significantly lower volume (0 vs 773.96K average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** SIMO price up 9.6% with lower than average volume (579.76K vs 768.96K average, 0.8x), weak move that may not be sustainable
<!-- STAGE5_END -->
