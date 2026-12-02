---
ticker: WOLF
name: "Wolfspeed Inc."
pillar: SEMI_SUBSYSTEMS
tier: MIRAGE_SHORT
net_score: -82.27
quant_composite_score: 8.86
market_cap: 998230387.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 10.0
s5_sv_pct: 56.83
s5_dtc: 9.72
s5_pc_vol: 0.286
s5_em_5d_pct: 14.09
s5_div: 0.284
s5_wc_mat: null
s5_updated: "2026-12-02"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/small
- tier/mirage_short
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: dd47d216182642b9357b40604ba1747aeca2927fe80f2807d80b6cb19b2d487a
---

# Wolfspeed Inc. (WOLF)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -82.27 / 8.86 |
| Market Cap | $998.2M (Sweet Spot $2B-$80B: No) |
| Price | 18.63 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.025 / 1.016 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (0.75%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 35% / -3.0 |
| 10-K Corpus / Degraded | 13894 chars / No |
| Primary Risk | Moderate bear-trap risk: Post-bankruptcy 'fresh start' balance sheet and $1.5B DoD backstop provide a structural floor, mitigating pure distress risk despite low AltmanZ. |
| Tribunal Summary | Wolfspeed is a distressed asset that has already undergone Chapter 11 restructuring. The thesis relies on operational execution post-restructuring. The $1.5B DoD loan and emerging from bankruptcy provide a significant 'floor' against total insolvency, reducing the probability of a catastrophic free-fall compared to a standard distressed equity. However, the stock remains highly speculative with mi |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[NVTS]], [[ON]], [[STM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.0 | 56.83% | 9.72 | 0.2862 | 14.09% | 0.2844 | None |

### PRO Anomalies
- **[medium] `options_oi_wall_concentration`:** WOLF has a large put open-interest wall at the $20 strike for 2026-12-18: 11,187 contracts, 17% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `analyst_target_divergence`:** Analyst mean target $24.00 sits 28% above current price $18.63 for WOLF (2 analysts)
- **[medium] `price_sentiment_divergence`:** WOLF price up 3.8% with lower than average volume (1.62M vs 2.56M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
