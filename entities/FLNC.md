---
ticker: FLNC
name: "Fluence Energy, Inc."
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -83.89
quant_composite_score: 8.05
market_cap: 1005733905.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 45.33
s5_dtc: 3.62
s5_pc_vol: 0.987
s5_em_5d_pct: 13.4
s5_div: 0.0
s5_wc_mat: 0.707
s5_updated: "2026-12-14"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/watchlist
- gate/note_convexity
- signal/filing_risk
wiki_state_hash: 17515e58d5a276f24bd03c1cb067538a691084a59052da7a53460d08583fb24f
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
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.018 / 1.053 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 32 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 51, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 45.33% | 3.62 | 0.9868 | 13.4% | 0.0 | 0.707 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $6.46 was 29% above FLNC's recorded price of $5.00 (20 analysts)
- **[medium] `price_sentiment_divergence`:** FLNC price down 7.9% with lower than average volume (6.63M vs 12.13M average, 0.5x), weak move that may not be sustainable
- **[high] `short_volume_ratio_spike`:** Short selling pressure on FLNC surged to 154% of volume, well above its 20-day avg of 20%

### SEC Item 1A Risk Diff (10-K 2026-11-23, mat=0.707)
- [MODIFIED] We have experienced, and may continue to experience, manufacturing delays, supply chain disruptions, quality issues, and production constraints that have adversely affected, and may continue to advers
- [MODIFIED] •the imposition of additional trade legislation or regulations and additional duties, tariffs, and other charges on imports and exports; •changes to the interpretation or enforcement priorities of exi
<!-- STAGE5_END -->
