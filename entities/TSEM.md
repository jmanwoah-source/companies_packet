---
ticker: TSEM
name: "Tower Semiconductor Ltd."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 73.41
quant_composite_score: 86.71
market_cap: 15105795815.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -22.65
s5_sv_pct: 60.77
s5_dtc: 3.13
s5_pc_vol: 0.172
s5_em_5d_pct: 9.28
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-25"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 3e15acfe276b8c4e6d9e09de1d55638eda78da38d3bcb09d249428036d8b0069
---

# Tower Semiconductor Ltd. (TSEM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 73.41 / 86.71 |
| Market Cap | $15.11B (Sweet Spot $2B-$80B: Yes) |
| Price | 133.07 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.953 / 0.157 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8033 / 0.9783 / 0.821 |
| Primary 0.45d Spread / OI / DTE | 47.01% / 1 / 57 |
| 25d Skew Norm / 5d Delta | -0.0263 / -0.0886 |
| 25d Call Wing (Spread / OI) | 40.74% / 4.0 |
| 25d Put Wing (Spread / OI) | 40.00% / 0.0 |
| Risk Note |  | convexity_gate: spread 47.0%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 46, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.14%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 10700 chars / No |
| Primary Risk | Thin short wing in debit spread structure creates gamma risk; short interest spike (33%) indicates near-term volatility headwind. |
| Tribunal Summary | Bullish fundamentals (record rev, AI photonics) clash with structural options risk (thin short wing) and rising short interest (6.28M shares). Thin liquidity amplifies downside if short squeeze reverses. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[GFS]], [[INTC]], [[UMC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -22.65 | 60.77% | 3.13 | 0.1718 | 9.28% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $262.20 was 97% above TSEM's recorded price of $133.07 (10 analysts)
- **[medium] `price_sentiment_divergence`:** TSEM price down 3.7% with significantly lower volume (789.63K vs 2.08M average, 0.4x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** TSEM shows unusual volume drop: 789.63K vs 2.08M average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
