---
ticker: AXTI
name: "AXT, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 29.09
quant_composite_score: 64.55
market_cap: 2709075308.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 18.46
s5_sv_pct: 38.13
s5_dtc: 1.61
s5_pc_vol: 1.2
s5_em_5d_pct: 13.13
s5_div: 0.191
s5_wc_mat: 0.293
s5_updated: "2026-12-24"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: bb0651e1ad084c63dd7e16e8c33ceb302dfc1a610bb3a16d7fc689e689605614
---

# AXT, Inc. (AXTI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 29.09 / 64.55 |
| Market Cap | $2.71B (Sweet Spot $2B-$80B: Yes) |
| Price | 41.22 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.670 / 0.416 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0340 / 1.2086 / 0.856 |
| Primary 0.45d Spread / OI / DTE | 27.16% / 2218 / 57 |
| 25d Skew Norm / 5d Delta | -0.0221 / -0.0552 |
| 25d Call Wing (Spread / OI) | 40.00% / 1405.0 |
| 25d Put Wing (Spread / OI) | 25.45% / 708.0 |
| Risk Note |  | convexity_gate: spread 27.2% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-18 (days: 56, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 18.46 | 38.13% | 1.61 | 1.1996 | 13.13% | 0.1908 | 0.293 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $82.77 was 126% above AXTI's recorded price of $36.60 (7 analysts)
- **[medium] `short_interest_spike`:** Short interest in AXTI rose 24% to 17.93M shares (29.2% of float, ~1.6 days to cover)
- **[medium] `price_sentiment_divergence`:** AXTI price up 5.8% with significantly lower volume (0 vs 7.05M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
