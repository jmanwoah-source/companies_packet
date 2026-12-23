---
ticker: SIMO
name: "Silicon Motion Technology Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 46.57
quant_composite_score: 73.28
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
s5_d30: 0.0
s5_sv_pct: 54.89
s5_dtc: 1.22
s5_pc_vol: 1.085
s5_em_5d_pct: 9.49
s5_div: 0.454
s5_wc_mat: null
s5_updated: "2026-12-23"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: b3f315d367270c7c191559ad0824d1ccad13b81b3687cdf9ee5fea55265fa58c
---

# Silicon Motion Technology Corporation (SIMO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 46.57 / 73.28 |
| Market Cap | $5.45B (Sweet Spot $2B-$80B: Yes) |
| Price | 162.40 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.764 / 0.335 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7223 / 0.9438 / 0.765 |
| Primary 0.45d Spread / OI / DTE | 37.10% / 0 / 58 |
| 25d Skew Norm / 5d Delta | 0.2057 / 0.1963 |
| 25d Call Wing (Spread / OI) | 37.40% / 15.0 |
| 25d Put Wing (Spread / OI) | 46.00% / 0.0 |
| Risk Note |  | convexity_gate: spread 37.1%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 41, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 54.89% | 1.22 | 1.0851 | 9.49% | 0.4537 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $361.27 was 129% above SIMO's recorded price of $157.17 (11 analysts)
- **[medium] `price_sentiment_divergence`:** SIMO price down 3.0% with significantly lower volume (0 vs 720.54K average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** SIMO price up 6.3% with significantly lower volume (0 vs 773.96K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
