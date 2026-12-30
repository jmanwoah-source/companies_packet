---
ticker: SIMO
name: "Silicon Motion Technology Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 42.79
quant_composite_score: 71.39
market_cap: 5183290744.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -15.52
s5_sv_pct: 50.53
s5_dtc: 2.55
s5_pc_vol: 0.238
s5_em_5d_pct: 9.76
s5_div: 0.188
s5_wc_mat: null
s5_updated: "2026-12-30"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 79a4191dc72cef2a77c73e45396147cc7fe85b86cff0698dfdf7035c723c6069
---

# Silicon Motion Technology Corporation (SIMO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 42.79 / 71.39 |
| Market Cap | $5.18B (Sweet Spot $2B-$80B: Yes) |
| Price | 154.47 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.668 / 0.280 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7727 / 0.6750 / 1.145 |
| Primary 0.45d Spread / OI / DTE | 60.00% / 0 / 51 |
| 25d Skew Norm / 5d Delta | 0.1509 / 0.1506 |
| 25d Call Wing (Spread / OI) | 92.17% / 2.0 |
| 25d Put Wing (Spread / OI) | 84.02% / 5.0 |
| Risk Note |  | convexity_gate: spread 60.0%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 34, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -15.52 | 50.53% | 2.55 | 0.2383 | 9.76% | 0.1875 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $361.27 was 137% above SIMO's recorded price of $152.34 (11 analysts)
- **[medium] `short_interest_spike`:** Short interest in SIMO rose 44% to 1.90M shares (~2.6 days to cover)
- **[medium] `sentiment_price_divergence`:** SIMO sentiment reads bullish (1.00) while the share price fell 2.7% on Dec 29
<!-- STAGE5_END -->
