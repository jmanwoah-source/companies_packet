---
ticker: SIMO
name: "Silicon Motion Technology Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 62.52
quant_composite_score: 81.26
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
s5_d30: -9.54
s5_sv_pct: 70.41
s5_dtc: 1.22
s5_pc_vol: 0.547
s5_em_5d_pct: 11.62
s5_div: -0.025
s5_wc_mat: null
s5_updated: "2026-12-10"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: b34056a395128d423cd7c40cb412ad6028c59084ffb299b4b8ee51b49fc207e2
---

# Silicon Motion Technology Corporation (SIMO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 62.52 / 81.26 |
| Market Cap | $5.30B (Sweet Spot $2B-$80B: Yes) |
| Price | 158.04 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.668 / 0.044 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8288 / 1.1818 / 0.701 |
| Primary 0.45d Spread / OI / DTE | 47.44% / 91 / 36 |
| 25d Skew Norm / 5d Delta | 0.0378 / N/A |
| 25d Call Wing (Spread / OI) | 42.20% / 154.0 |
| 25d Put Wing (Spread / OI) | 66.67% / 113.0 |
| Risk Note |  | convexity_gate: spread 47.4%; OI 91 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 54, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 70.41% | 1.22 | 0.5468 | 11.62% | -0.0251 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $361.27 was 132% above SIMO's recorded price of $155.48 (11 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SIMO surged to 176% of volume, well above its 20-day avg of 18%
- **[medium] `price_sentiment_divergence`:** SIMO price up 4.8% with significantly lower volume (0 vs 985.34K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
