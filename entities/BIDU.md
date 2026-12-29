---
ticker: BIDU
name: "Baidu, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 14.53
quant_composite_score: 57.26
market_cap: 21540280300.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 1.53
s5_sv_pct: 48.12
s5_dtc: 4.48
s5_pc_vol: 0.606
s5_em_5d_pct: 5.5
s5_div: -0.041
s5_wc_mat: null
s5_updated: "2026-12-29"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: ca3734af2edee33a31cf11beb8b00a7cfd69f7e199d41d5815b803bc764a30f7
---

# Baidu, Inc. (BIDU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 14.53 / 57.26 |
| Market Cap | $21.54B (Sweet Spot $2B-$80B: Yes) |
| Price | 63.41 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / OK |
| Bull / Bear Edge | 0.572 / 0.448 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4243 / 0.4313 / 0.984 |
| Primary 0.45d Spread / OI / DTE | 20.41% / 491 / 52 |
| 25d Skew Norm / 5d Delta | 0.0349 / -0.0610 |
| 25d Call Wing (Spread / OI) | 16.22% / 785.0 |
| 25d Put Wing (Spread / OI) | 18.75% / 787.0 |
| Risk Note |  | convexity_gate: spread 20.4% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-25 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.10%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-30 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 48% / -5.0 |
| 10-K Corpus / Degraded | 10043 chars / No |
| Primary Risk | AltmanZ 1.19 indicates financial distress risk. Near-term margin compression due to ad weakness and heavy AI investment. High execution risk on Kunlunxin IPO. |
| Tribunal Summary | Bullish AI Cloud growth (94% YoY) is offset by AltmanZ 1.19 distress signal and explicit margin pressure from ad headwinds/capex. Thin short wing amplifies downside if AI monetization lags. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[BABA]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.53 | 48.12% | 4.48 | 0.6064 | 5.5% | -0.0414 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $113.91 was 87% above BIDU's recorded price of $60.90 (31 analysts)
- **[medium] `price_sentiment_divergence`:** BIDU price down 4.0% with significantly lower volume (0 vs 2.76M average, 0.0x), weak move that may not be sustainable
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on BIDU surged to 29% of volume, well above its 20-day avg of 18%

### Active Narratives
- US Approves Nearly 900,000 Nvidia and AMD AI Chips for Chinese Firms Including Alibaba and Tencent *(sent=0.4827586206896552)*
- TSMC and Samsung Pause Chip Shipments to China Under New U.S. Export Rules *(sent=-0.5)*
<!-- STAGE5_END -->
