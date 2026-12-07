---
ticker: NET
name: "Cloudflare, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -57.34
quant_composite_score: 21.33
market_cap: 124839338876.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -33.21
s5_sv_pct: 54.78
s5_dtc: 1.72
s5_pc_vol: 0.578
s5_em_5d_pct: 10.45
s5_div: 0.015
s5_wc_mat: 0.216
s5_updated: "2026-12-07"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
wiki_state_hash: 17e98f9578f28f940d1e260778001bc14b42e0ef948578d8e856616a6a9b6c79
---

# Cloudflare, Inc. (NET)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -57.34 / 21.33 |
| Market Cap | $124.84B (Sweet Spot $2B-$80B: No) |
| Price | 384.01 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.287 / 0.842 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7153 / 0.9001 / 0.795 |
| Primary 0.45d Spread / OI / DTE | 6.22% / 629 / 39 |
| 25d Skew Norm / 5d Delta | 0.0610 / 0.0110 |
| 25d Call Wing (Spread / OI) | 10.05% / 248.0 |
| 25d Put Wing (Spread / OI) | 11.22% / 2555.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -33.21 | 54.78% | 1.72 | 0.5779 | 10.45% | 0.0152 | 0.216 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** NET sentiment reads bullish (0.14) while the share price fell 4.9% on Dec 6
- **[high] `analyst_called_it`:** NET rose 31.9% over the 5 sessions to Dec 3. Bernstein raised its price target to $181 on Sep 17, 69 days before the move began. Of the 10 firms that published a price target on NET in the 90 days before the move, 9 had revised upward, 1 had revised downward and 0 left targets unchanged.
- **[high] `mention_anomaly`:** NET experiencing extreme mention volume spike: 239 mentions (4.5σ above its recent baseline)
<!-- STAGE5_END -->
