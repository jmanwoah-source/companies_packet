---
ticker: AXTI
name: "AXT, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -7.64
quant_composite_score: 46.18
market_cap: 2412010282.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -26.52
s5_sv_pct: 50.58
s5_dtc: 1.61
s5_pc_vol: 0.421
s5_em_5d_pct: 16.22
s5_div: 0.226
s5_wc_mat: null
s5_updated: "2026-12-10"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: c5968532bdd45c4c12ee2ac0871d20521870328c945ecd719bda5680aaefb40b
---

# AXT, Inc. (AXTI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -7.64 / 46.18 |
| Market Cap | $2.41B (Sweet Spot $2B-$80B: Yes) |
| Price | 36.70 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.446 / 0.511 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.1567 / 1.6271 / 0.711 |
| Primary 0.45d Spread / OI / DTE | 23.38% / 203 / 36 |
| 25d Skew Norm / 5d Delta | 0.0637 / 0.0330 |
| 25d Call Wing (Spread / OI) | 64.41% / 941.0 |
| 25d Put Wing (Spread / OI) | 38.71% / 499.0 |
| Risk Note |  | convexity_gate: spread 23.4% |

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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -26.52 | 50.58% | 1.61 | 0.421 | 16.22% | 0.2259 | None |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** AXTI sentiment reads bullish (1.00) while the share price fell 3.4% on Dec 9
- **[medium] `analyst_target_divergence`:** Analyst mean target $82.77 was 139% above AXTI's recorded price of $34.62 (7 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on AXTI surged to 92% of volume, well above its 20-day avg of 15%
<!-- STAGE5_END -->
