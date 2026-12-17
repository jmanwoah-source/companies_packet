---
ticker: AXTI
name: "AXT, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 7.56
quant_composite_score: 53.78
market_cap: 2212214335.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 9.54
s5_sv_pct: 41.31
s5_dtc: 1.61
s5_pc_vol: 0.227
s5_em_5d_pct: 15.53
s5_div: 0.1
s5_wc_mat: 0.293
s5_updated: "2026-12-17"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 6440a12ee570e508e3a45dae3a84b5bf84fd29030c3ff4261a7544d4286ed971
---

# AXT, Inc. (AXTI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 7.56 / 53.78 |
| Market Cap | $2.21B (Sweet Spot $2B-$80B: Yes) |
| Price | 33.66 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.534 / 0.470 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9675 / 1.4966 / 0.646 |
| Primary 0.45d Spread / OI / DTE | 22.86% / 0 / 43 |
| 25d Skew Norm / 5d Delta | 0.0896 / 0.0277 |
| 25d Call Wing (Spread / OI) | 47.62% / 0.0 |
| 25d Put Wing (Spread / OI) | 22.64% / 0.0 |
| Risk Note |  | convexity_gate: spread 22.9%; OI 0 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.54 | 41.31% | 1.61 | 0.227 | 15.53% | 0.0999 | 0.293 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** AXTI sentiment reads bearish (-0.07) while the share price rose 11.3% on Dec 16
- **[medium] `analyst_target_divergence`:** Analyst mean target $82.77 was 134% above AXTI's recorded price of $35.26 (7 analysts)
- **[medium] `short_interest_spike`:** Short interest in AXTI rose 24% to 17.93M shares (29.2% of float, ~1.6 days to cover)
<!-- STAGE5_END -->
