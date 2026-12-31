---
ticker: AXTI
name: "AXT, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 44.86
quant_composite_score: 72.43
market_cap: 2314083979.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 10.49
s5_sv_pct: 47.73
s5_dtc: 3.26
s5_pc_vol: 1.701
s5_em_5d_pct: 14.09
s5_div: 0.066
s5_wc_mat: 0.293
s5_updated: "2026-12-31"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 5a186fa7fbbfcdd6bc76146b0f2643c27379074abc86b34e4014572fff01e2c1
---

# AXT, Inc. (AXTI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 44.86 / 72.43 |
| Market Cap | $2.31B (Sweet Spot $2B-$80B: Yes) |
| Price | 35.21 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.668 / 0.258 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.0465 / 1.1035 / 0.948 |
| Primary 0.45d Spread / OI / DTE | 18.75% / 2085 / 50 |
| 25d Skew Norm / 5d Delta | 0.0367 / N/A |
| 25d Call Wing (Spread / OI) | 7.59% / 2216.0 |
| 25d Put Wing (Spread / OI) | 40.96% / 144.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-18 (days: 49, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.49 | 47.73% | 3.26 | 1.7007 | 14.09% | 0.0655 | 0.293 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $82.77 was 156% above AXTI's recorded price of $32.31 (7 analysts)
- **[high] `options_pc_ratio_extreme`:** AXTI put/call volume ratio reached the 99th percentile of its 1-year range (1.70): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** AXTI price down 3.2% with significantly lower volume (0 vs 6.69M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
