---
ticker: FLNC
name: "Fluence Energy, Inc."
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -81.66
quant_composite_score: 9.17
market_cap: 1318517149.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 23.85
s5_sv_pct: 53.35
s5_dtc: 3.62
s5_pc_vol: 0.261
s5_em_5d_pct: 13.13
s5_div: 0.875
s5_wc_mat: 0.707
s5_updated: "2026-12-24"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/watchlist
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
wiki_state_hash: cfa8c0d03d84240ee63fee3517e429723bd31d83422f113b8bcc182b4be0a116
---

# Fluence Energy, Inc. (FLNC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -81.66 / 9.17 |
| Market Cap | $1.32B (Sweet Spot $2B-$80B: No) |
| Price | 6.55 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.091 / 1.066 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.1595 / 1.0792 / 1.074 |
| Primary 0.45d Spread / OI / DTE | 15.38% / 703 / 57 |
| 25d Skew Norm / 5d Delta | -0.0038 / -0.0336 |
| 25d Call Wing (Spread / OI) | 10.53% / 643.0 |
| 25d Put Wing (Spread / OI) | 22.22% / 543.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 41, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.08%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-23 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 7% / +5.0 |
| 10-K Corpus / Degraded | 8767 chars / No |
| Primary Risk | No fortress cash, no backlog inflection, no strategic buyout floor. AltmanZ 1.08 and Piotroski 0 confirm fragility. Supply chain/quality risks in 10-K support bearish thesis. |
| Tribunal Summary | No bear trap signals. AltmanZ 1.08 and Piotroski 0 indicate severe distress. 10-K highlights manufacturing delays and supply chain risks. No backlog growth or cash fortress to support price. Bearish thesis confirmed. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 23.85 | 53.35% | 3.62 | 0.2605 | 13.13% | 0.875 | 0.707 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** FLNC price up 4.1% with significantly lower volume (0 vs 7.85M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** FLNC price down 8.2% with significantly lower volume (0 vs 7.80M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** FLNC price up 16.1% with significantly lower volume (0 vs 8.65M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-K 2026-11-23, mat=0.707)
- [MODIFIED] We have experienced, and may continue to experience, manufacturing delays, supply chain disruptions, quality issues, and production constraints that have adversely affected, and may continue to advers
- [MODIFIED] •the imposition of additional trade legislation or regulations and additional duties, tariffs, and other charges on imports and exports; •changes to the interpretation or enforcement priorities of exi
<!-- STAGE5_END -->
