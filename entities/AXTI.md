---
ticker: AXTI
name: "AXT, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 19.18
quant_composite_score: 59.59
market_cap: 2412010282.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 19.08
s5_sv_pct: 49.07
s5_dtc: 1.15
s5_pc_vol: 0.433
s5_em_5d_pct: 15.81
s5_div: 0.135
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 408276b6e4187fd0218da3ab41eea9e3d7934f43f02988b410e8cc28a188e0fd
---

# AXT, Inc. (AXTI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 19.18 / 59.59 |
| Market Cap | $2.41B (Sweet Spot $2B-$80B: Yes) |
| Price | 36.70 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.724 / 0.559 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.1296 / 1.6969 / 0.666 |
| Primary 0.45d Spread / OI / DTE | 36.62% / 0 / 46 |
| 25d Skew Norm / 5d Delta | 0.1263 / 0.0556 |
| 25d Call Wing (Spread / OI) | 75.00% / 0.0 |
| 25d Put Wing (Spread / OI) | 30.51% / 0.0 |
| Risk Note |  | convexity_gate: spread 36.6%; OI 0 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 19.08 | 49.07% | 1.15 | 0.433 | 15.81% | 0.1345 | None |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** AXTI sentiment reads bullish (0.29) while the share price fell 9.0% on Dec 6
- **[medium] `analyst_target_divergence`:** Analyst mean target $82.77 was 125% above AXTI's recorded price of $36.70 (7 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on AXTI surged to 23% of volume, well above its 20-day avg of 14%
<!-- STAGE5_END -->
