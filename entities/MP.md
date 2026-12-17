---
ticker: MP
name: "MP Materials Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -28.81
quant_composite_score: 35.6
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
s5_d30: -34.58
s5_sv_pct: 44.07
s5_dtc: 5.5
s5_pc_vol: 0.315
s5_em_5d_pct: 9.69
s5_div: 0.067
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 968b3d83e289b9951def17100278a4b965cba37989e87dbd0a541eaceb6d5fd2
---

# MP Materials Corp. (MP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -28.81 / 35.60 |
| Market Cap | $6.28B (Sweet Spot $2B-$80B: Yes) |
| Price | 35.23 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.386 / 0.638 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6812 / 0.6704 / 1.016 |
| Primary 0.45d Spread / OI / DTE | 23.24% / 119 / 43 |
| 25d Skew Norm / 5d Delta | -0.0270 / -0.0702 |
| 25d Call Wing (Spread / OI) | 26.09% / 54.0 |
| 25d Put Wing (Spread / OI) | 51.01% / 4.0 |
| Risk Note |  | convexity_gate: spread 23.2% |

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
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -34.58 | 44.07% | 5.5 | 0.3149 | 9.69% | 0.0665 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $62.94 was 93% above MP's recorded price of $32.52 (16 analysts)
- **[medium] `price_sentiment_divergence`:** MP price down 2.4% with significantly lower volume (0 vs 6.62M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** MP sentiment reads bullish (0.33) while the share price fell 3.5% on Dec 14
<!-- STAGE5_END -->
