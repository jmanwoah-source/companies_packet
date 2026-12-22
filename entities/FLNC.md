---
ticker: FLNC
name: "Fluence Energy, Inc."
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -79.77
quant_composite_score: 10.11
market_cap: 1318517149.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 10.51
s5_sv_pct: 35.09
s5_dtc: 3.62
s5_pc_vol: 0.228
s5_em_5d_pct: 15.19
s5_div: 0.7
s5_wc_mat: 0.707
s5_updated: "2026-12-18"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/watchlist
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
wiki_state_hash: 7195e46713e42b9b03d27198a94ff0888eae4ad675d95308c0fa2cd4761224e2
---

# Fluence Energy, Inc. (FLNC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -79.77 / 10.11 |
| Market Cap | $1.32B (Sweet Spot $2B-$80B: No) |
| Price | 6.55 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.100 / 1.028 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.0943 / 1.0422 / 1.050 |
| Primary 0.45d Spread / OI / DTE | 26.67% / 678 / 59 |
| 25d Skew Norm / 5d Delta | -0.0775 / -0.1247 |
| 25d Call Wing (Spread / OI) | 13.33% / 546.0 |
| 25d Put Wing (Spread / OI) | 31.58% / 515.0 |
| Risk Note |  | convexity_gate: spread 26.7% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.08%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-14 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 10% / +5.0 |
| 10-K Corpus / Degraded | 8684 chars / No |
| Primary Risk | No fortress cash, no backlog inflection, no buyout floor. Severe distress (Z=1.0) and short interest confirm PUT thesis. |
| Tribunal Summary | No bear trap signals. AltmanZ 1.00 and Piotroski 0/9 confirm fragility. 10-K cites manufacturing delays and supply chain disruptions. Short volume spike (154%) and weak fundamentals support bearish outlook. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.51 | 35.09% | 3.62 | 0.2281 | 15.19% | 0.7 | 0.707 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** FLNC price up 16.1% with significantly lower volume (0 vs 8.65M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** FLNC price up 6.9% with lower than average volume (7.15M vs 8.97M average, 0.8x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** FLNC sentiment reads bearish (-1.00) while the share price rose 0.8% on Dec 14

### SEC Item 1A Risk Diff (10-K 2026-11-23, mat=0.707)
- [MODIFIED] We have experienced, and may continue to experience, manufacturing delays, supply chain disruptions, quality issues, and production constraints that have adversely affected, and may continue to advers
- [MODIFIED] •the imposition of additional trade legislation or regulations and additional duties, tariffs, and other charges on imports and exports; •changes to the interpretation or enforcement priorities of exi
<!-- STAGE5_END -->
