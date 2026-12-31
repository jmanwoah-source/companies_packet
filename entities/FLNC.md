---
ticker: FLNC
name: "Fluence Energy, Inc."
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -66.83
quant_composite_score: 16.59
market_cap: 1297396737.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 4.01
s5_sv_pct: 43.16
s5_dtc: 5.78
s5_pc_vol: 0.581
s5_em_5d_pct: 13.06
s5_div: 0.488
s5_wc_mat: 0.707
s5_updated: "2026-12-31"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/watchlist
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
wiki_state_hash: bf0cfcfb1d75bd6eddec9e0290eee460234fe0fbe171f4cbe5736f4fe51015b9
---

# Fluence Energy, Inc. (FLNC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -66.83 / 16.59 |
| Market Cap | $1.30B (Sweet Spot $2B-$80B: No) |
| Price | 6.45 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.106 / 0.792 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 1.1309 / 0.8876 / 1.274 |
| Primary 0.45d Spread / OI / DTE | 60.87% / 761 / 50 |
| 25d Skew Norm / 5d Delta | -0.1123 / N/A |
| 25d Call Wing (Spread / OI) | 46.15% / 658.0 |
| 25d Put Wing (Spread / OI) | 54.55% / 770.0 |
| Risk Note |  | convexity_gate: spread 60.9% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 34, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: GRID (0.08%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-30 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 8742 chars / No |
| Primary Risk | No earnings transcript to confirm guidance. 10-K explicitly cites manufacturing delays, supply chain disruptions, and quality issues. No backlog/RPO inflection or fortress cash found. |
| Tribunal Summary | PUT thesis supported by AltmanZ 1.07 and PiotroskiF 0/9. 10-K confirms operational fragility (delays, quality issues). No transcript guidance to suggest rebound. No bear trap signals (cash/backlog) present. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 43.16% | 5.78 | 0.5814 | 13.06% | 0.4879 | 0.707 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** FLNC price down 2.7% with lower than average volume (4.97M vs 7.18M average, 0.7x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** FLNC sentiment reads bullish (1.00) while the share price fell 1.9% on Dec 29
- **[medium] `options_pc_ratio_extreme`:** FLNC put/call volume ratio reached the 95th percentile of its 1-year range (1.30): put activity is unusually heavy relative to this stock's own history.

### SEC Item 1A Risk Diff (10-K 2026-11-23, mat=0.707)
- [MODIFIED] We have experienced, and may continue to experience, manufacturing delays, supply chain disruptions, quality issues, and production constraints that have adversely affected, and may continue to advers
- [MODIFIED] •the imposition of additional trade legislation or regulations and additional duties, tariffs, and other charges on imports and exports; •changes to the interpretation or enforcement priorities of exi
<!-- STAGE5_END -->
