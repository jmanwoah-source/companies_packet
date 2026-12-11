---
ticker: MP
name: "MP Materials Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -24.49
quant_composite_score: 37.75
market_cap: 7070107928.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -56.39
s5_sv_pct: 40.92
s5_dtc: 5.5
s5_pc_vol: 0.589
s5_em_5d_pct: 9.42
s5_div: 0.272
s5_wc_mat: null
s5_updated: "2026-12-11"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
wiki_state_hash: b4beaf72c20fbf5e0a2c3f29247a6059cb544f918b1f11156db5cdad0e85ec62
---

# MP Materials Corp. (MP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -24.49 / 37.75 |
| Market Cap | $7.07B (Sweet Spot $2B-$80B: Yes) |
| Price | 39.66 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.424 / 0.636 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6808 / 0.7184 / 0.948 |
| Primary 0.45d Spread / OI / DTE | 6.17% / 1413 / 35 |
| 25d Skew Norm / 5d Delta | 0.0432 / 0.0896 |
| 25d Call Wing (Spread / OI) | 18.75% / 9217.0 |
| 25d Put Wing (Spread / OI) | 13.51% / 3993.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: REMX (7.69%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 6151 chars / No |
| Primary Risk | Fortress balance sheet ($1.8B cash), major strategic floor (DoW/Apple), and high AltmanZ (3.13) strongly contradict bearish thesis. |
| Tribunal Summary | MP Materials is a strategic national asset with fortress liquidity ($1.8B) and secured demand (DoW/Apple). The PUT thesis is severely undermined by the lack of financial distress and presence of government-backed revenue floors, creating a high risk of a squeeze or fundamental rebound. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -56.39 | 40.92% | 5.5 | 0.5886 | 9.42% | 0.2721 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.00 was 76% above MP's recorded price of $36.29 (16 analysts)
- **[medium] `price_sentiment_divergence`:** MP price down 6.3% with significantly lower volume (0 vs 6.82M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** MP sentiment reads bullish (0.30) while the share price fell 5.4% on Dec 9
<!-- STAGE5_END -->
