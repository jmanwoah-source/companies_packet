---
ticker: FLNC
name: "Fluence Energy, Inc."
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -83.89
quant_composite_score: 8.05
market_cap: 1005733905.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 32.09
s5_sv_pct: 51.02
s5_dtc: 3.62
s5_pc_vol: 0.363
s5_em_5d_pct: 14.3
s5_div: null
s5_wc_mat: 0.707
s5_updated: "2026-12-15"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/watchlist
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
wiki_state_hash: 98b8eb776653d7a26ff7b8d111e072f2ffa11a8e5e6cc5a42e3502b101e3d77b
---

# Fluence Energy, Inc. (FLNC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -83.89 / 8.05 |
| Market Cap | $1.01B (Sweet Spot $2B-$80B: No) |
| Price | 5.00 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.018 / 1.053 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.0728 / 1.1291 / 0.950 |
| Primary 0.45d Spread / OI / DTE | 22.22% / 1432 / 31 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 50.00% / 6985.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: spread 22.2% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.07%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-14 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 10% / +5.0 |
| 10-K Corpus / Degraded | 8684 chars / No |
| Primary Risk | No fortress cash, no backlog inflection, no buyout floor. Severe distress (Z=1.0) and short interest confirm PUT thesis. |
| Tribunal Summary | No bear trap signals. AltmanZ 1.00 and Piotroski 0/9 confirm fragility. 10-K cites manufacturing delays and supply chain disruptions. Short volume spike (154%) and weak fundamentals support bearish outlook. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 32.09 | 51.02% | 3.62 | 0.3628 | 14.3% | None | 0.707 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $6.46 was 28% above FLNC's recorded price of $5.04 (20 analysts)
- **[medium] `sentiment_price_divergence`:** FLNC sentiment reads bearish (-1.00) while the share price rose 0.8% on Dec 14
- **[medium] `price_sentiment_divergence`:** FLNC price down 7.9% with lower than average volume (6.63M vs 12.13M average, 0.5x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-K 2026-11-23, mat=0.707)
- [MODIFIED] We have experienced, and may continue to experience, manufacturing delays, supply chain disruptions, quality issues, and production constraints that have adversely affected, and may continue to advers
- [MODIFIED] •the imposition of additional trade legislation or regulations and additional duties, tariffs, and other charges on imports and exports; •changes to the interpretation or enforcement priorities of exi
<!-- STAGE5_END -->
