---
ticker: TSEM
name: "Tower Semiconductor Ltd."
pillar: NEXTGEN_COMPUTE
tier: GOLDEN
net_score: 88.76
quant_composite_score: 94.38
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
s5_d30: -4.01
s5_sv_pct: 52.8
s5_dtc: 1.61
s5_pc_vol: 1.201
s5_em_5d_pct: 11.55
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/golden
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: a3d01d78199e7e3e9087019febff66419da8f337ec13f1f17a088fadf078067e
---

# Tower Semiconductor Ltd. (TSEM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 88.76 / 94.38 |
| Market Cap | $15.11B (Sweet Spot $2B-$80B: Yes) |
| Price | 133.15 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.332 / 0.133 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8290 / 1.2668 / 0.654 |
| Primary 0.45d Spread / OI / DTE | 54.70% / 0 / 49 |
| 25d Skew Norm / 5d Delta | 0.0470 / -0.2307 |
| 25d Call Wing (Spread / OI) | 129.63% / 0.0 |
| 25d Put Wing (Spread / OI) | 100.64% / 0.0 |
| Risk Note |  | convexity_gate: spread 54.7%; OI 0 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GFS]], [[INTC]], [[UMC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 52.8% | 1.61 | 1.201 | 11.55% | None | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[GFS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $267.31 was 84% above TSEM's $145.12 price on Dec 4 (10 analysts)
- **[medium] `short_interest_spike`:** Short interest in TSEM rose 33% to 6.28M shares (5.6% of float, ~1.6 days to cover)
- **[medium] `sentiment_price_divergence`:** TSEM sentiment reads bearish (-1.00) while the share price rose 2.6% on Dec 3
<!-- STAGE5_END -->
