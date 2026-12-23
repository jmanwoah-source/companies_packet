---
ticker: KLAC
name: "KLA Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 56.46
quant_composite_score: 78.23
market_cap: 199118719317.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 26.69
s5_sv_pct: 21.44
s5_dtc: 1.84
s5_pc_vol: 0.256
s5_em_5d_pct: 7.84
s5_div: 0.007
s5_wc_mat: 0.826
s5_updated: "2026-12-23"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 53065696ea638c863e9ff21c07718850bc6db2eccb411774eaf71adaf38dfc7c
---

# KLA Corporation (KLAC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 56.46 / 78.23 |
| Market Cap | $199.12B (Sweet Spot $2B-$80B: No) |
| Price | 152.82 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.808 / 0.264 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5698 / 0.7615 / 0.748 |
| Primary 0.45d Spread / OI / DTE | 20.54% / 2115 / 58 |
| 25d Skew Norm / 5d Delta | 0.1021 / 0.0246 |
| 25d Call Wing (Spread / OI) | 43.90% / 208.0 |
| 25d Put Wing (Spread / OI) | 16.79% / 263.0 |
| Risk Note |  | convexity_gate: spread 20.5% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (4.58%), QTUM (0.95%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[AMAT]], [[FORM]], [[LRCX]], [[ONTO]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 26.69 | 21.44% | 1.84 | 0.2555 | 7.84% | 0.0075 | 0.826 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $206.81 was 49% above KLAC's recorded price of $138.40 (26 analysts)
- **[medium] `options_pc_ratio_extreme`:** KLAC put/call volume ratio fell to the 2nd percentile of its 1-year range (0.26): call activity is unusually dominant relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** KLAC price down 5.9% with significantly lower volume (0 vs 11.41M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.826)
- [MODIFIED] ITEM 1A. RISK FACTORS Other than the risk factor listed below, there have been no material changes in our risk factors since our Annual Report on Form 10-K for the fiscal year ended June 30, 2026. Ref
<!-- STAGE5_END -->
