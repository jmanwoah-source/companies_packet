---
ticker: AMAT
name: "Applied Materials, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 32.9
quant_composite_score: 66.45
market_cap: 255220937669.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -30.87
s5_sv_pct: 24.94
s5_dtc: 1.83
s5_pc_vol: 1.075
s5_em_5d_pct: 9.83
s5_div: -0.056
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 242093d89c82e709cb37e36698e3d9de539cf552b11177b6126b6d831ce72775
---

# Applied Materials, Inc. (AMAT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 32.90 / 66.45 |
| Market Cap | $255.22B (Sweet Spot $2B-$80B: No) |
| Price | 321.60 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.576 / 0.286 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6681 / 0.9742 / 0.686 |
| Primary 0.45d Spread / OI / DTE | 8.91% / 652 / 38 |
| 25d Skew Norm / 5d Delta | 0.1141 / 0.0453 |
| 25d Call Wing (Spread / OI) | 13.48% / 691.0 |
| 25d Put Wing (Spread / OI) | 11.24% / 1900.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: SMH (4.06%), QTUM (0.91%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 15500 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 9.97), strong AI-driven backlog growth, no customer concentration or inventory stall risks identified in transcript. |
| Tribunal Summary | Thin short wing and low liquidity (IV 63%) pose execution risk, but fundamentals are pristine. Bearish sentiment anomaly (-5.7% move) contradicts strong guidance. No bull traps found. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ACLS]], [[KLAC]], [[LRCX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -30.87 | 24.94% | 1.83 | 1.0754 | 9.83% | -0.0559 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[KLAC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $557.43 was 78% above AMAT's recorded price of $312.06 (35 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on AMAT surged to 56% of volume, well above its 20-day avg of 10%
- **[medium] `price_sentiment_divergence`:** AMAT price down 3.0% with lower than average volume (6.32M vs 8.24M average, 0.8x), weak move that may not be sustainable

### Active Narratives
- Nvidia Investors Urge a Deliberate CEO Search as Petition to Reinstate Huang Grows Ahead of Earnings *(sent=-0.3523809523809524)*
- Applied Materials Beats Q4 Estimates on 53% Revenue Growth, Guides Q1 Above $11 Billion on AI Demand *(sent=0.3928571428571429)*
<!-- STAGE5_END -->
