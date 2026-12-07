---
ticker: TSEM
name: "Tower Semiconductor Ltd."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 88.19
quant_composite_score: 94.09
market_cap: 15114877228.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 5.53
s5_sv_pct: 62.73
s5_dtc: 1.61
s5_pc_vol: 1.708
s5_em_5d_pct: 12.1
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: a535be95aa4c3bfc30f4b60e8062423c7328da9bd38c3597a55a06714319a6d7
---

# Tower Semiconductor Ltd. (TSEM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 88.19 / 94.09 |
| Market Cap | $15.11B (Sweet Spot $2B-$80B: Yes) |
| Price | 133.15 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.265 / 0.089 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8133 / 1.2434 / 0.654 |
| Primary 0.45d Spread / OI / DTE | 66.67% / 66 / 39 |
| 25d Skew Norm / 5d Delta | 0.0714 / 0.0131 |
| 25d Call Wing (Spread / OI) | 52.00% / 87.0 |
| 25d Put Wing (Spread / OI) | 43.75% / 123.0 |
| Risk Note |  | convexity_gate: spread 66.7%; OI 66 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.82%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 10700 chars / No |
| Primary Risk | Thin short wing in debit spread structure creates gamma risk; short interest spike (33%) indicates near-term volatility headwind. |
| Tribunal Summary | Bullish fundamentals (record rev, AI photonics) clash with structural options risk (thin short wing) and rising short interest (6.28M shares). Thin liquidity amplifies downside if short squeeze reverses. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[GFS]], [[INTC]], [[UMC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.53 | 62.73% | 1.61 | 1.7083 | 12.1% | None | None |

### PRO Anomalies
- **[medium] `short_interest_spike`:** Short interest in TSEM rose 33% to 6.28M shares (5.6% of float, ~1.6 days to cover)
- **[medium] `analyst_target_divergence`:** Analyst mean target $267.31 was 100% above TSEM's recorded price of $133.15 (10 analysts)
- **[medium] `sentiment_price_divergence`:** TSEM sentiment reads bearish (-1.00) while the share price rose 2.6% on Dec 3
<!-- STAGE5_END -->
