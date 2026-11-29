---
ticker: AXTI
name: "AXT, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 21.56
quant_composite_score: 60.78
market_cap: 2390321906.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.73
s5_sv_pct: 37.53
s5_dtc: 1.15
s5_pc_vol: 0.545
s5_em_5d_pct: 17.66
s5_div: 0.044
s5_wc_mat: null
s5_updated: "2026-11-29"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 32cfaffe34efc0a70dfb31fdb3921c0a14482740a08d9f0c32e1eba8f5e07369
---

# AXT, Inc. (AXTI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 21.56 / 60.78 |
| Market Cap | $2.39B (Sweet Spot $2B-$80B: Yes) |
| Price | 36.37 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / OK |
| Bull / Bear Edge | 0.602 / 0.416 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.1438 / 1.8139 / 0.631 |
| Primary 0.45d Spread / OI / DTE | 14.43% / 495 / 48 |
| 25d Skew Norm / 5d Delta | 0.1433 / N/A |
| 25d Call Wing (Spread / OI) | 4.65% / 1550.0 |
| 25d Put Wing (Spread / OI) | 8.96% / 4080.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-07T13:34Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 35% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Customer Concentration | 10.0% |
| Primary Risk | The primary structural threat is the 45.58% YoY share count expansion, but this is mitigated by the psfv_carveout rule (Rule a) which identifies the dilution as accretive funding for hyper-growth (PSFV 0.748) rather than a death spiral, leaving geopolitical and China-specific regulatory risks as the |
| Tribunal Summary | The long thesis relies on the company's ability to convert aggressive capital raises into revenue growth, evidenced by a 45.58% increase in share count. While the engine signals confirm this dilution is currently accretive (PSFV 0.748) and margins are expanding (GM +1108 bps QoQ), the business model is heavily exposed to PRC regulatory and trade risks, including the uncertainty of the Tongmei IPO and potential export restrictions. The lack of disclosed customer concentration data suggests a diversified but potentially fragmented customer base, where no single anchor client provides a safety ne |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.73 | 37.53% | 1.15 | 0.5453 | 17.66% | 0.0442 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $82.77 sits 127% above current price $36.37 for AXTI (7 analysts)
- **[medium] `price_sentiment_divergence`:** AXTI price up 13.7% with lower than average volume (7.99M vs 11.50M average, 0.7x), weak move that may not be sustainable
- **[medium] `options_skew_extreme`:** AXTI 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
