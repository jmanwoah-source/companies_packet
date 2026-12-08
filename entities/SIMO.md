---
ticker: SIMO
name: "Silicon Motion Technology Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 54.3
quant_composite_score: 77.15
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
s5_d30: -5.79
s5_sv_pct: 59.3
s5_dtc: 1.22
s5_pc_vol: 0.373
s5_em_5d_pct: 11.13
s5_div: -0.196
s5_wc_mat: null
s5_updated: "2026-12-08"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: ea76031c576cd15a83466960a91ce8678764719b06fae015ceabdf438a955daf
---

# Silicon Motion Technology Corporation (SIMO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 54.30 / 77.15 |
| Market Cap | $5.30B (Sweet Spot $2B-$80B: Yes) |
| Price | 158.04 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.672 / 0.154 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8607 / 1.2034 / 0.715 |
| Primary 0.45d Spread / OI / DTE | 40.00% / 90 / 38 |
| 25d Skew Norm / 5d Delta | 0.0373 / 0.1001 |
| 25d Call Wing (Spread / OI) | 77.23% / 7.0 |
| 25d Put Wing (Spread / OI) | 57.89% / 109.0 |
| Risk Note |  | convexity_gate: spread 40.0%; OI 90 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 56, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.79 | 59.3% | 1.22 | 0.3734 | 11.13% | -0.1957 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $361.27 was 144% above SIMO's recorded price of $147.92 (11 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SIMO surged to 168% of volume, well above its 20-day avg of 18%
- **[medium] `price_sentiment_divergence`:** SIMO price down 6.4% with significantly lower volume (490.66K vs 1.00M average, 0.5x), weak move that may not be sustainable
<!-- STAGE5_END -->
