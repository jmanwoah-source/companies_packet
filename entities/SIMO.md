---
ticker: SIMO
name: "Silicon Motion Technology Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 67.62
quant_composite_score: 83.81
market_cap: 5011487490.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -2.68
s5_sv_pct: 47.66
s5_dtc: 1.22
s5_pc_vol: 0.368
s5_em_5d_pct: 11.62
s5_div: 0.339
s5_wc_mat: null
s5_updated: "2026-12-14"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: cfd58d0f5aede933c99ea0ea635fe9d4be4f319eb58fddbaf29558b8f21e531b
---

# Silicon Motion Technology Corporation (SIMO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 67.62 / 83.81 |
| Market Cap | $5.01B (Sweet Spot $2B-$80B: Yes) |
| Price | 149.35 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.784 / 0.085 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8676 / 1.1509 / 0.754 |
| Primary 0.45d Spread / OI / DTE | 31.39% / 61 / 32 |
| 25d Skew Norm / 5d Delta | 0.0188 / -0.1636 |
| 25d Call Wing (Spread / OI) | 96.59% / 216.0 |
| 25d Put Wing (Spread / OI) | 47.27% / 26.0 |
| Risk Note |  | convexity_gate: spread 31.4%; OI 61 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 50, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -2.68 | 47.66% | 1.22 | 0.3684 | 11.62% | 0.3394 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $361.27 was 141% above SIMO's recorded price of $149.35 (11 analysts)
- **[medium] `price_sentiment_divergence`:** SIMO price down 5.5% with significantly lower volume (463.90K vs 991.37K average, 0.5x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** SIMO shows unusual volume drop: 463.90K vs 991.37K average (0.5x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
