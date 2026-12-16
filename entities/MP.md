---
ticker: MP
name: "MP Materials Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -8.85
quant_composite_score: 45.57
market_cap: 6280380794.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -33.14
s5_sv_pct: 46.38
s5_dtc: 5.5
s5_pc_vol: 0.45
s5_em_5d_pct: 9.83
s5_div: 0.195
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: a46aa283f8ca4df4c2d31066ff7889e7f4a0451dc59cedc16562b85da64a7033
---

# MP Materials Corp. (MP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -8.85 / 45.57 |
| Market Cap | $6.28B (Sweet Spot $2B-$80B: Yes) |
| Price | 35.23 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.501 / 0.577 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6925 / 0.6772 / 1.023 |
| Primary 0.45d Spread / OI / DTE | 21.95% / 3842 / 30 |
| 25d Skew Norm / 5d Delta | 0.0175 / -0.0257 |
| 25d Call Wing (Spread / OI) | 27.75% / 1523.0 |
| 25d Put Wing (Spread / OI) | 11.76% / 3391.0 |
| Risk Note |  | convexity_gate: spread 22.0% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: REMX (7.33%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 6151 chars / No |
| Primary Risk | Fortress balance sheet ($1.8B cash), major strategic floor (DoW/Apple), and high AltmanZ (3.13) strongly contradict bearish thesis. |
| Tribunal Summary | MP Materials is a strategic national asset with fortress liquidity ($1.8B) and secured demand (DoW/Apple). The PUT thesis is severely undermined by the lack of financial distress and presence of government-backed revenue floors, creating a high risk of a squeeze or fundamental rebound. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -33.14 | 46.38% | 5.5 | 0.4503 | 9.83% | 0.1954 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $62.94 was 89% above MP's recorded price of $33.18 (16 analysts)
- **[medium] `price_sentiment_divergence`:** MP price down 2.4% with significantly lower volume (0 vs 6.62M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** MP sentiment reads bullish (0.33) while the share price fell 3.5% on Dec 14
<!-- STAGE5_END -->
