---
ticker: SIMO
name: "Silicon Motion Technology Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 69.45
quant_composite_score: 84.72
market_cap: 5303083247.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -18.46
s5_sv_pct: 45.54
s5_dtc: 1.22
s5_pc_vol: 1.694
s5_em_5d_pct: 11.34
s5_div: 0.028
s5_wc_mat: null
s5_updated: "2026-12-11"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: da7b2f1e9ef1844549b7953bb4b4cc8174ef3644b54c73082c86f97f6990308e
---

# Silicon Motion Technology Corporation (SIMO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 69.45 / 84.72 |
| Market Cap | $5.30B (Sweet Spot $2B-$80B: Yes) |
| Price | 158.04 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.770 / 0.042 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7840 / 1.1481 / 0.683 |
| Primary 0.45d Spread / OI / DTE | 35.75% / 91 / 35 |
| 25d Skew Norm / 5d Delta | -0.0034 / N/A |
| 25d Call Wing (Spread / OI) | 22.22% / 14.0 |
| 25d Put Wing (Spread / OI) | 57.85% / 113.0 |
| Risk Note |  | convexity_gate: spread 35.7%; OI 91 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 53, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.46 | 45.54% | 1.22 | 1.6944 | 11.34% | 0.0283 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $361.27 was 145% above SIMO's recorded price of $146.93 (11 analysts)
- **[medium] `price_sentiment_divergence`:** SIMO price down 5.5% with significantly lower volume (463.90K vs 991.37K average, 0.5x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** SIMO shows unusual volume drop: 463.90K vs 991.37K average (0.5x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
