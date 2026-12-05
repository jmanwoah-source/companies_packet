---
ticker: SNPS
name: "Synopsys, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -24.12
quant_composite_score: 37.94
market_cap: 77890714767.0
execution_sweet_spot: true
options_gate: "NOTE_EARNINGS"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -11.64
s5_sv_pct: 16.84
s5_dtc: 3.8
s5_pc_vol: 1.65
s5_em_5d_pct: 8.25
s5_div: -0.332
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_earnings
- signal/skew_extreme
wiki_state_hash: 02d7b6785ff6569e7438f51a308bb7ee3db640b5d47dce9eb507d939a572b953
---

# Synopsys, Inc. (SNPS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -24.12 / 37.94 |
| Market Cap | $77.89B (Sweet Spot $2B-$80B: Yes) |
| Price | 406.45 |
| Options Gate / Structure | NOTE_EARNINGS / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.443 / 0.652 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5522 / 0.5425 / 1.018 |
| Primary 0.45d Spread / OI / DTE | 32.85% / 0 / 49 |
| 25d Skew Norm / 5d Delta | 0.0427 / -0.0552 |
| 25d Call Wing (Spread / OI) | 73.97% / 0.0 |
| 25d Put Wing (Spread / OI) | 57.84% / 0.0 |
| Risk Note |  | convexity_gate: spread 32.8%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-08 (days: 3, tag: EARNINGS_BINARY_AVOID)
- Constituent ETFs: SMH (2.26%), QTUM (1.21%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CDNS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -11.64 | 16.84% | 3.8 | 1.6504 | 8.25% | -0.3318 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $591.49 was 38% above SNPS's $425.95 price on Dec 4 (26 analysts)
- **[medium] `options_skew_extreme`:** SNPS 25-delta skew steepened to the 95th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `sentiment_price_divergence`:** SNPS sentiment reads bullish (0.33) while the share price fell 2.0% on Dec 2
<!-- STAGE5_END -->
