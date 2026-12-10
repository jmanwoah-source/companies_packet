---
ticker: SBAC
name: "SBA Communications Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -1.99
quant_composite_score: 49.01
market_cap: 18974567600.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 49.46
s5_dtc: 3.46
s5_pc_vol: 6.25
s5_em_5d_pct: 4.81
s5_div: 0.255
s5_wc_mat: 0.471
s5_updated: "2026-12-10"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 9fd33066a5cae05169cd7d01fb30c9b9c1b18405916d93cdac57eedec192dae5
---

# SBA Communications Corporation (SBAC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -1.99 / 49.01 |
| Market Cap | $18.97B (Sweet Spot $2B-$80B: Yes) |
| Price | 181.70 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.461 / 0.478 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3546 / 0.3737 / 0.949 |
| Primary 0.45d Spread / OI / DTE | 62.18% / 11 / 36 |
| 25d Skew Norm / 5d Delta | -0.1244 / N/A |
| 25d Call Wing (Spread / OI) | 120.00% / 38.0 |
| 25d Put Wing (Spread / OI) | 126.96% / 13.0 |
| Risk Note |  | convexity_gate: spread 62.2%; OI 11 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (4.92%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[AMT]], [[CCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 49.46% | 3.46 | 6.25 | 4.81% | 0.2545 | 0.471 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SBAC surged to 214% of volume, well above its 20-day avg of 15%
- **[medium] `options_pc_ratio_extreme`:** SBAC put/call volume ratio reached the 95th percentile of its 1-year range (6.25): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** SBAC price up 3.3% with significantly lower volume (0 vs 843.79K average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-K 2026-02-27, mat=0.471)
- [MODIFIED] Recently, the U.S. wireless service provider market has reduced to three nationwide wireless service providers, AT&T Wireless, T-Mobile, and Verizon Wireless, and our dependence on these three wireles
- [MODIFIED] Tigo (1) 11.3% 5.8% 5.6% (1)The increase in site leasing revenue derived from Tigo was due to the sites purchased from Millicom during the year ended December 31, 2025.
<!-- STAGE5_END -->
