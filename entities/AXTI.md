---
ticker: AXTI
name: "AXT, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 14.97
quant_composite_score: 57.48
market_cap: 2412010282.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 9.56
s5_sv_pct: 41.97
s5_dtc: 1.61
s5_pc_vol: 1.324
s5_em_5d_pct: 16.36
s5_div: 0.254
s5_wc_mat: null
s5_updated: "2026-12-11"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 4863129a5b36bb365fa022420d6654bf3a12ef478dc418216f280ac784a59994
---

# AXT, Inc. (AXTI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 14.97 / 57.48 |
| Market Cap | $2.41B (Sweet Spot $2B-$80B: Yes) |
| Price | 36.70 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / OK |
| Bull / Bear Edge | 0.552 / 0.424 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0895 / 1.4812 / 0.736 |
| Primary 0.45d Spread / OI / DTE | 20.00% / 341 / 35 |
| 25d Skew Norm / 5d Delta | 0.0619 / -0.0644 |
| 25d Call Wing (Spread / OI) | 18.87% / 953.0 |
| 25d Put Wing (Spread / OI) | 10.91% / 4654.0 |
| Risk Note |  | convexity_gate: spread 20.0% |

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
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.56 | 41.97% | 1.61 | 1.3237 | 16.36% | 0.254 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $82.77 was 153% above AXTI's recorded price of $32.67 (7 analysts)
- **[medium] `short_interest_spike`:** Short interest in AXTI rose 24% to 17.93M shares (29.2% of float, ~1.6 days to cover)
- **[medium] `options_pc_ratio_extreme`:** AXTI put/call volume ratio reached the 97th percentile of its 1-year range (1.32): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
