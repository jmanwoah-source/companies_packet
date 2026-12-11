---
ticker: NET
name: "Cloudflare, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -75.06
quant_composite_score: 12.47
market_cap: 124839338876.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -64.82
s5_sv_pct: 38.46
s5_dtc: 2.46
s5_pc_vol: 1.203
s5_em_5d_pct: 9.9
s5_div: -0.198
s5_wc_mat: 0.216
s5_updated: "2026-12-11"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 3bb496e3ba3574d8d4fe934a4e78e0b30b40bcc5c92a18851e028dfb5e630d67
---

# Cloudflare, Inc. (NET)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -75.06 / 12.47 |
| Market Cap | $124.84B (Sweet Spot $2B-$80B: No) |
| Price | 384.01 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.212 / 1.041 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6986 / 0.9273 / 0.753 |
| Primary 0.45d Spread / OI / DTE | 10.58% / 765 / 35 |
| 25d Skew Norm / 5d Delta | 0.0720 / 0.0398 |
| 25d Call Wing (Spread / OI) | 11.19% / 781.0 |
| 25d Put Wing (Spread / OI) | 10.97% / 2716.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 60, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (2.23%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | AltmanZ 10.91 indicates fortress balance sheet, creating severe bear-trap risk for a PUT trade despite weak fundamentals. |
| Tribunal Summary | Strong balance sheet (Z=10.91) and SaaS model provide downside cushion. High cash reserves prevent distress-driven collapse, risking short squeeze despite profitability issues. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -64.82 | 38.46% | 2.46 | 1.2027 | 9.9% | -0.1983 | 0.216 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** NET price down 5.4% with significantly lower volume (0 vs 4.70M average, 0.0x), weak move that may not be sustainable
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NET surged to 143% of volume, well above its 20-day avg of 25%
- **[medium] `price_sentiment_divergence`:** NET price down 7.0% with significantly lower volume (0 vs 4.61M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
