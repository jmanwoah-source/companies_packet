---
ticker: MTSI
name: "MACOM Technology Solutions Holdings, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 45.12
quant_composite_score: 72.56
market_cap: 18844435590.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 14.55
s5_sv_pct: 34.63
s5_dtc: 2.29
s5_pc_vol: 1.553
s5_em_5d_pct: 9.76
s5_div: null
s5_wc_mat: 0.714
s5_updated: "2026-12-31"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/filing_risk
- signal/sympathy_lag
wiki_state_hash: 9320fe99dde5c986fbc2c539cd560a53051f3be2387b53d29bc67c8aceb149c2
---

# MACOM Technology Solutions Holdings, Inc. (MTSI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 45.12 / 72.56 |
| Market Cap | $18.84B (Sweet Spot $2B-$80B: Yes) |
| Price | 245.41 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.689 / 0.275 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7236 / 0.7024 / 1.030 |
| Primary 0.45d Spread / OI / DTE | 16.27% / 164 / 50 |
| 25d Skew Norm / 5d Delta | 0.0857 / N/A |
| 25d Call Wing (Spread / OI) | 44.44% / 1221.0 |
| 25d Put Wing (Spread / OI) | 26.24% / 40.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 35, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: XSD (2.74%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-09 / N/A |
| Triage / Kill Risk / Score Adj | N/A / 0% / N/A |
| 10-K Corpus / Degraded | 0 chars / No |
| Customer Concentration | unknown% |
| WIP Inventory Stall | Yes — low |
| Primary Risk | none |
| Tribunal Summary | A=73 B=58 C=95 fin=78 mc=16112732482 kill=0% MODERATE_BULL |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CRDO]], [[MXL]], [[SMTC]], [[SWKS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.55 | 34.63% | 2.29 | 1.5526 | 9.76% | None | 0.714 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[CRDO]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $318.35 was 38% above MTSI's recorded price of $229.15 (17 analysts)
- **[medium] `sentiment_price_divergence`:** MTSI sentiment reads bullish (0.50) while the share price fell 0.6% on Dec 30
- **[medium] `price_sentiment_divergence`:** MTSI price down 3.8% with significantly lower volume (0 vs 1.23M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-K 2026-11-12, mat=0.714)
- [MODIFIED] The semiconductor industry is highly cyclical and characterized by constant and rapid technological change, price erosion, product obsolescence, evolving standards, short product lifecycles and signif
- [MODIFIED] In the fiscal year ended October 2, 2026, no direct customers individually accounted for 10% or more of our revenue and sales to our top 10 direct and distribution customers accounted for an aggregate
<!-- STAGE5_END -->
