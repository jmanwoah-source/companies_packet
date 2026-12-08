---
ticker: MP
name: "MP Materials Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -16.05
quant_composite_score: 41.98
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
s5_d30: 0.46
s5_sv_pct: 52.58
s5_dtc: 4.79
s5_pc_vol: 0.299
s5_em_5d_pct: 9.9
s5_div: 0.17
s5_wc_mat: null
s5_updated: "2026-12-08"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
wiki_state_hash: dac2cae245a53fcbd97c51aa6016042d500783819b5d70f8cd1292a14c7301bc
---

# MP Materials Corp. (MP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -16.05 / 41.98 |
| Market Cap | $7.07B (Sweet Spot $2B-$80B: Yes) |
| Price | 39.66 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.442 / 0.579 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6705 / 0.6804 / 0.985 |
| Primary 0.45d Spread / OI / DTE | 7.01% / 9496 / 38 |
| 25d Skew Norm / 5d Delta | 0.0374 / -0.1749 |
| 25d Call Wing (Spread / OI) | 16.22% / 3621.0 |
| 25d Put Wing (Spread / OI) | 8.00% / 4018.0 |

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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.46 | 52.58% | 4.79 | 0.2993 | 9.9% | 0.1703 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.50 was 71% above MP's recorded price of $37.52 (16 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on MP surged to 81% of volume, well above its 20-day avg of 22%
- **[medium] `price_sentiment_divergence`:** MP price down 5.4% with lower than average volume (4.43M vs 6.78M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
