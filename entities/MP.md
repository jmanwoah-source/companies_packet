---
ticker: MP
name: "MP Materials Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -24.63
quant_composite_score: 37.68
market_cap: 7070107928.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -39.45
s5_sv_pct: 39.82
s5_dtc: 5.5
s5_pc_vol: 0.544
s5_em_5d_pct: 9.69
s5_div: 0.152
s5_wc_mat: null
s5_updated: "2026-12-10"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
wiki_state_hash: eea64d0173e558dc6109194fffa73340ed3b60ca830f732655c69810eed00d6a
---

# MP Materials Corp. (MP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -24.63 / 37.68 |
| Market Cap | $7.07B (Sweet Spot $2B-$80B: Yes) |
| Price | 39.66 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.405 / 0.619 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7175 / 0.6761 / 1.061 |
| Primary 0.45d Spread / OI / DTE | 10.00% / 1418 / 36 |
| 25d Skew Norm / 5d Delta | -0.0081 / 0.1055 |
| 25d Call Wing (Spread / OI) | 12.12% / 3794.0 |
| 25d Put Wing (Spread / OI) | 14.52% / 3977.0 |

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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -39.45 | 39.82% | 5.5 | 0.5439 | 9.69% | 0.152 | None |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** MP sentiment reads bullish (0.30) while the share price fell 5.4% on Dec 9
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.00 was 65% above MP's recorded price of $38.73 (16 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on MP surged to 133% of volume, well above its 20-day avg of 22%
<!-- STAGE5_END -->
