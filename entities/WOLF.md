---
ticker: WOLF
name: "Wolfspeed Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -90.16
quant_composite_score: 4.92
market_cap: 1098428499.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.03
s5_sv_pct: 42.41
s5_dtc: 10.6
s5_pc_vol: 0.153
s5_em_5d_pct: 13.81
s5_div: -0.104
s5_wc_mat: null
s5_updated: "2026-12-10"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/small
- tier/neutral
- gate/approved
- liquidity/thin_risk
wiki_state_hash: c579cd352b9b0e07b15098e30017a24cc71b409ebdbb8f75216b32cede761cd5
---

# Wolfspeed Inc. (WOLF)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -90.16 / 4.92 |
| Market Cap | $1.10B (Sweet Spot $2B-$80B: No) |
| Price | 20.50 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.048 / 1.307 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0343 / 1.1562 / 0.895 |
| Primary 0.45d Spread / OI / DTE | 18.58% / 518 / 36 |
| 25d Skew Norm / 5d Delta | 0.0052 / 0.0111 |
| 25d Call Wing (Spread / OI) | 20.90% / 934.0 |
| 25d Put Wing (Spread / OI) | 34.15% / 1682.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (0.80%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-09 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 45% / -5.0 |
| 10-K Corpus / Degraded | 14610 chars / No |
| Primary Risk | Conditional $1.5B DoD loan and Ch11 emergence provide liquidity floor. AI/EV demand absorption cited. High short interest (113%) risks squeeze. |
| Tribunal Summary | PUT thesis challenged by Ch11 restructuring completion and massive $1.5B government loan commitment. Management cites AI data center demand absorbing capacity. Short squeeze risk elevated (113% short vol). |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[NVTS]], [[ON]], [[STM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.03 | 42.41% | 10.6 | 0.1533 | 13.81% | -0.1042 | None |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** WOLF sentiment reads bearish (-1.00) while the share price rose 6.8% on Dec 8
- **[high] `short_volume_ratio_spike`:** Short selling pressure on WOLF surged to 132% of volume, well above its 20-day avg of 21%
- **[medium] `price_sentiment_divergence`:** WOLF price up 6.8% with lower than average volume (1.64M vs 2.69M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
