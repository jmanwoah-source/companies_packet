---
ticker: AMAT
name: "Applied Materials, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 64.45
quant_composite_score: 82.23
market_cap: 234186322560.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 6.9
s5_sv_pct: 21.46
s5_dtc: 3.64
s5_pc_vol: 1.53
s5_em_5d_pct: 8.39
s5_div: -0.014
s5_wc_mat: 0.707
s5_updated: "2026-12-31"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 655d650157ddc287b597866ee27d03c93a78862d4c3d09e0571e1e0aca9cc074
---

# Applied Materials, Inc. (AMAT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 64.45 / 82.23 |
| Market Cap | $234.19B (Sweet Spot $2B-$80B: No) |
| Price | 297.52 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / OK |
| Bull / Bear Edge | 0.754 / 0.103 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6374 / 0.6763 / 0.943 |
| Primary 0.45d Spread / OI / DTE | 14.53% / 331 / 50 |
| 25d Skew Norm / 5d Delta | 0.0871 / N/A |
| 25d Call Wing (Spread / OI) | 18.56% / 671.0 |
| 25d Put Wing (Spread / OI) | 13.00% / 759.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (4.01%), QTUM (1.02%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 15500 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 9.97), strong AI-driven backlog growth, no customer concentration or inventory stall risks identified in transcript. |
| Tribunal Summary | Thin short wing and low liquidity (IV 63%) pose execution risk, but fundamentals are pristine. Bearish sentiment anomaly (-5.7% move) contradicts strong guidance. No bull traps found. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ACLS]], [[KLAC]], [[LRCX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.9 | 21.46% | 3.64 | 1.53 | 8.39% | -0.014 | 0.707 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $539.69 was 85% above AMAT's recorded price of $291.13 (35 analysts)
- **[medium] `price_sentiment_divergence`:** AMAT price down 2.3% with lower than average volume (5.00M vs 7.14M average, 0.7x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** AMAT price up 2.2% with significantly lower volume (0 vs 7.21M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-K 2026-12-11, mat=0.707)
- [MODIFIED] The industries in which we operate, including the global semiconductor industry, have historically been cyclical and are subject to volatility in customer demand. Demand for our products and services 
- [MODIFIED] Our business and the industries we serve are subject to uncertain and adverse economic and business conditions, including volatility in financial markets, national debt, fiscal or monetary concerns, i

### Active Narratives
- Nvidia Investors Urge a Deliberate CEO Search as Petition to Reinstate Huang Grows Ahead of Earnings *(sent=-0.3523809523809524)*
- Applied Materials Beats Q4 Estimates on 53% Revenue Growth, Guides Q1 Above $11 Billion on AI Demand *(sent=0.3928571428571429)*
<!-- STAGE5_END -->
