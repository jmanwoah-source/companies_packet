---
ticker: TSEM
name: "Tower Semiconductor Ltd."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 67.07
quant_composite_score: 83.53
market_cap: 14626751264.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 2.83
s5_sv_pct: 55.62
s5_dtc: 2.22
s5_pc_vol: 0.238
s5_em_5d_pct: 12.1
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-11"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 2b9cc603b4d6e1d62f731341f07b808f15ccec3874bb6c24b3ac84ff8141c6d0
---

# Tower Semiconductor Ltd. (TSEM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 67.07 / 83.53 |
| Market Cap | $14.63B (Sweet Spot $2B-$80B: Yes) |
| Price | 128.85 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.904 / 0.214 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8204 / 1.1544 / 0.711 |
| Primary 0.45d Spread / OI / DTE | 58.49% / 70 / 35 |
| 25d Skew Norm / 5d Delta | 0.2087 / 0.1617 |
| 25d Call Wing (Spread / OI) | 83.54% / 86.0 |
| 25d Put Wing (Spread / OI) | 84.75% / 141.0 |
| Risk Note |  | convexity_gate: spread 58.5%; OI 70 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 60, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (0.74%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 10700 chars / No |
| Primary Risk | Thin short wing in debit spread structure creates gamma risk; short interest spike (33%) indicates near-term volatility headwind. |
| Tribunal Summary | Bullish fundamentals (record rev, AI photonics) clash with structural options risk (thin short wing) and rising short interest (6.28M shares). Thin liquidity amplifies downside if short squeeze reverses. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[GFS]], [[INTC]], [[UMC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 2.83 | 55.62% | 2.22 | 0.2384 | 12.1% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $267.31 was 120% above TSEM's recorded price of $121.44 (10 analysts)
- **[medium] `price_sentiment_divergence`:** TSEM price down 6.4% with significantly lower volume (0 vs 2.68M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** TSEM sentiment reads bearish (-0.40) while the share price rose 3.8% on Dec 9
<!-- STAGE5_END -->
