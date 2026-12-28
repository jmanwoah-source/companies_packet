---
ticker: AXTI
name: "AXT, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 45.84
quant_composite_score: 72.92
market_cap: 2314083979.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 5.53
s5_sv_pct: 39.93
s5_dtc: 3.26
s5_pc_vol: 0.333
s5_em_5d_pct: 13.4
s5_div: 0.299
s5_wc_mat: 0.293
s5_updated: "2026-12-28"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 0ea0ca0ddefbfa030a4a52cc72cf0eba298c45b9e690906cc082ae7b6b3e0144
---

# AXT, Inc. (AXTI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 45.84 / 72.92 |
| Market Cap | $2.31B (Sweet Spot $2B-$80B: Yes) |
| Price | 35.21 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.777 / 0.356 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9984 / 1.2194 / 0.819 |
| Primary 0.45d Spread / OI / DTE | 19.35% / 2234 / 53 |
| 25d Skew Norm / 5d Delta | 0.0910 / 0.0489 |
| 25d Call Wing (Spread / OI) | 30.14% / 1654.0 |
| 25d Put Wing (Spread / OI) | 21.54% / 739.0 |
| Risk Note |  | convexity_gate: spread 19.4% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-18 (days: 52, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.53 | 39.93% | 3.26 | 0.3333 | 13.4% | 0.2986 | 0.293 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $82.77 was 135% above AXTI's recorded price of $35.21 (7 analysts)
- **[medium] `short_interest_spike`:** Short interest in AXTI rose 24% to 17.93M shares (29.2% of float, ~1.6 days to cover)
- **[medium] `price_sentiment_divergence`:** AXTI price down 3.8% with lower than average volume (3.95M vs 6.84M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
