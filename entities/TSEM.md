---
ticker: TSEM
name: "Tower Semiconductor Ltd."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 84.39
quant_composite_score: 92.2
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
s5_d30: 0.0
s5_sv_pct: 56.76
s5_dtc: 2.22
s5_pc_vol: 1.181
s5_em_5d_pct: 11.41
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-16"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 0413e799fae39fc79eba5851d7c3353cb242d11289384c3826847b78d327e7d1
---

# Tower Semiconductor Ltd. (TSEM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 84.39 / 92.20 |
| Market Cap | $14.63B (Sweet Spot $2B-$80B: Yes) |
| Price | 128.85 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.148 / 0.098 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8317 / 1.1155 / 0.746 |
| Primary 0.45d Spread / OI / DTE | 22.22% / 349 / 30 |
| 25d Skew Norm / 5d Delta | 0.0030 / -0.2057 |
| 25d Call Wing (Spread / OI) | 66.67% / 78.0 |
| 25d Put Wing (Spread / OI) | 39.25% / 2215.0 |
| Risk Note |  | convexity_gate: spread 22.2% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 56, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GFS]], [[INTC]], [[UMC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 56.76% | 2.22 | 1.1811 | 11.41% | None | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[INTC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $261.90 was 112% above TSEM's recorded price of $123.18 (10 analysts)
- **[medium] `price_sentiment_divergence`:** TSEM price down 2.6% with significantly lower volume (0 vs 2.33M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** TSEM price down 6.4% with significantly lower volume (0 vs 2.68M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
