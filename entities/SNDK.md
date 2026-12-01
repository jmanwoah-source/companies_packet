---
ticker: SNDK
name: "Sandisk Corporation"
pillar: AI_INFRA
tier: GOLDEN
net_score: 86.71
quant_composite_score: 93.36
market_cap: 97166568400.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 5.45
s5_sv_pct: 30.13
s5_dtc: 1.0
s5_pc_vol: 0.601
s5_em_5d_pct: 13.68
s5_div: -0.188
s5_wc_mat: null
s5_updated: "2026-12-01"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/golden
- gate/approved
- liquidity/normal
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: ce15d56784eea7523318ab85f34a931c1ae0d6736f232b801d06ebb73eaa01a8
---

# Sandisk Corporation (SNDK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 86.71 / 93.36 |
| Market Cap | $97.17B (Sweet Spot $2B-$80B: No) |
| Price | 85.36 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 1.123 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9265 / 1.5637 / 0.593 |
| Primary 0.45d Spread / OI / DTE | 10.53% / 581 / 45 |
| 25d Skew Norm / 5d Delta | 0.0367 / N/A |
| 25d Call Wing (Spread / OI) | 10.26% / 12030.0 |
| 25d Put Wing (Spread / OI) | 10.00% / 2589.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 7958 chars / No |
| Primary Risk | No bull traps found. Fortress balance sheet (Z=12.91), strong margins, AI tailwinds, and post-spin operational clarity support CALL thesis. |
| Tribunal Summary | Risk is low. Post-spin integration is complete. High margins and strong cash flow support valuation. No dilution or customer concentration risks identified in the provided materials. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[STX]], [[WDC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.45 | 30.13% | 1.0 | 0.6009 | 13.68% | -0.188 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[STX]], [[WDC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $238.92 sits 165% above current price $89.83 for SNDK (24 analysts)
- **[medium] `options_skew_extreme`:** SNDK 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `analyst_called_it`:** SNDK fell 20.6% over the 5 sessions to Nov 18. Vijay Rakesh at Mizuho Securities cut its price target to $1900 on Aug 14, 89 days before the move began. Of the 7 firms that published a price target on SNDK in the 90 days before the move, 1 had revised downward, 4 had revised upward and 2 left targets unchanged.

### Active Narratives
- US Stock Futures Rise as Tech Extends Rebound; Tesla and SpaceX in Focus on Merger Report *(sent=0.8)*
- Sandisk Jumps 16% as Kioxia and Nvidia Test 1.1 Petabytes of Flash as AI Memory in One Rack *(sent=0.9411764705882352)*
<!-- STAGE5_END -->
