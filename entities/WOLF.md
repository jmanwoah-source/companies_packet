---
ticker: WOLF
name: "Wolfspeed Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -90.85
quant_composite_score: 4.58
market_cap: 955364885.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "A_PLUS_LONG"
s5_d30: 10.88
s5_sv_pct: 51.53
s5_dtc: 10.6
s5_pc_vol: 1.032
s5_em_5d_pct: 13.95
s5_div: -0.214
s5_wc_mat: 0.751
s5_updated: "2026-12-15"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/small
- tier/neutral
- gate/note_low_liq
- action/a_plus_long
- signal/early_inst_bull
- signal/filing_risk
- signal/sympathy_lag
wiki_state_hash: 23fad537bfa25e9f99d6ae95ba51bfd188771e9c4808d6502652ce012a19f790
---

# Wolfspeed Inc. (WOLF)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -90.85 / 4.58 |
| Market Cap | $955.4M (Sweet Spot $2B-$80B: No) |
| Price | 17.83 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.025 / 1.316 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9992 / 1.1252 / 0.888 |
| Primary 0.45d Spread / OI / DTE | 20.25% / 1140 / 31 |
| 25d Skew Norm / 5d Delta | 0.0940 / 0.0888 |
| 25d Call Wing (Spread / OI) | 32.56% / 1458.0 |
| 25d Put Wing (Spread / OI) | 22.42% / 849.0 |
| Risk Note |  | convexity_gate: spread 20.3% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (0.75%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-09 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 45% / -5.0 |
| 10-K Corpus / Degraded | 14610 chars / No |
| Primary Risk | Conditional $1.5B DoD loan and Ch11 emergence provide liquidity floor. AI/EV demand absorption cited. High short interest (113%) risks squeeze. |
| Tribunal Summary | PUT thesis challenged by Ch11 restructuring completion and massive $1.5B government loan commitment. Management cites AI data center demand absorbing capacity. Short squeeze risk elevated (113% short vol). |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `A_PLUS_LONG` | **Signal Hubs:** [[HUB_SIGNAL_A_PLUS_LONG]] | [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[NVTS]], [[ON]], [[STM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.88 | 51.53% | 10.6 | 1.0324 | 13.95% | -0.2136 | 0.751 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[NVTS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $24.00 was 33% above WOLF's recorded price of $18.04 (2 analysts)
- **[medium] `price_sentiment_divergence`:** WOLF price down 5.7% with lower than average volume (1.57M vs 2.64M average, 0.6x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** WOLF sentiment reads bearish (-1.00) while the share price rose 6.8% on Dec 8

### SEC Item 1A Risk Diff (10-Q 2026-11-05, mat=0.751)
- [MODIFIED] Our business, financial condition, operating results and stock price can be materially and adversely affected by a number of factors, whether currently known or unknown, including but not limited to t
<!-- STAGE5_END -->
