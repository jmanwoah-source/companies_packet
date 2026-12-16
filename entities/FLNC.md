---
ticker: FLNC
name: "Fluence Energy, Inc."
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -80.51
quant_composite_score: 9.75
market_cap: 1005733905.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 21.47
s5_sv_pct: 40.16
s5_dtc: 3.62
s5_pc_vol: 0.297
s5_em_5d_pct: 14.64
s5_div: null
s5_wc_mat: 0.707
s5_updated: "2026-12-16"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/watchlist
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
- signal/filing_risk
wiki_state_hash: fc483789efe2c9fcae9c2393f94182a72a13b658b5b7994805849d9c7fcd958a
---

# Fluence Energy, Inc. (FLNC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -80.51 / 9.75 |
| Market Cap | $1.01B (Sweet Spot $2B-$80B: No) |
| Price | 5.00 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.058 / 1.004 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.1634 / 1.0971 / 1.060 |
| Primary 0.45d Spread / OI / DTE | 18.18% / 7028 / 30 |
| 25d Skew Norm / 5d Delta | 0.0173 / N/A |
| 25d Call Wing (Spread / OI) | 54.55% / 7609.0 |
| 25d Put Wing (Spread / OI) | 18.18% / 6747.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 49, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 21.47 | 40.16% | 3.62 | 0.2974 | 14.64% | None | 0.707 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** FLNC price up 6.9% with lower than average volume (7.15M vs 8.97M average, 0.8x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** FLNC sentiment reads bearish (-1.00) while the share price rose 0.8% on Dec 14
- **[medium] `analyst_target_divergence`:** Analyst mean target $6.46 was 28% above FLNC's recorded price of $5.04 (20 analysts)

### SEC Item 1A Risk Diff (10-K 2026-11-23, mat=0.707)
- [MODIFIED] We have experienced, and may continue to experience, manufacturing delays, supply chain disruptions, quality issues, and production constraints that have adversely affected, and may continue to advers
- [MODIFIED] •the imposition of additional trade legislation or regulations and additional duties, tariffs, and other charges on imports and exports; •changes to the interpretation or enforcement priorities of exi
<!-- STAGE5_END -->
