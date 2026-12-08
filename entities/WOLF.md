---
ticker: WOLF
name: "Wolfspeed Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -91.22
quant_composite_score: 4.39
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
s5_d30: 0.0
s5_sv_pct: 59.41
s5_dtc: 9.72
s5_pc_vol: 0.356
s5_em_5d_pct: 14.64
s5_div: -0.155
s5_wc_mat: null
s5_updated: "2026-12-08"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/small
- tier/neutral
- gate/approved
- liquidity/thin_risk
wiki_state_hash: 7676a55a1d4aba395801b2d12fd6222c25bbd1e9a67d80211f193efc9149a3eb
---

# Wolfspeed Inc. (WOLF)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -91.22 / 4.39 |
| Market Cap | $1.10B (Sweet Spot $2B-$80B: No) |
| Price | 20.50 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.050 / 1.359 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0528 / 1.1794 / 0.893 |
| Primary 0.45d Spread / OI / DTE | 16.04% / 429 / 38 |
| 25d Skew Norm / 5d Delta | 0.0140 / 0.1571 |
| 25d Call Wing (Spread / OI) | 34.21% / 838.0 |
| 25d Put Wing (Spread / OI) | 13.20% / 1677.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (0.80%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 35% / -5.0 |
| 10-K Corpus / Degraded | 14859 chars / No |
| Primary Risk | Post-bankruptcy restructuring provides a 'clean slate' balance sheet floor. $1.5B DoD backstop and emerging from Chapter 11 significantly reduce immediate insolvency risk, acting as a structural put floor despite low AltmanZ. |
| Tribunal Summary | PUT thesis supported by AltmanZ 0.36 and margin pressure, but thesis_kill_prob rises due to post-Ch11 restructuring floor and $1.5B government loan commitment which mitigates bankruptcy risk. Stock is a 'zombie' with state backing, not a free-fall. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[NVTS]], [[ON]], [[STM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 59.41% | 9.72 | 0.3558 | 14.64% | -0.155 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $24.00 was 26% above WOLF's recorded price of $18.98 (2 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on WOLF surged to 219% of volume, well above its 20-day avg of 21%
- **[medium] `price_sentiment_divergence`:** WOLF price down 7.4% with lower than average volume (1.79M vs 2.70M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
