---
ticker: AXTI
name: "AXT, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 28.3
quant_composite_score: 64.15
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
s5_d30: -24.18
s5_sv_pct: 41.67
s5_dtc: 3.26
s5_pc_vol: 0.368
s5_em_5d_pct: 14.23
s5_div: -0.277
s5_wc_mat: 0.293
s5_updated: "2026-12-30"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: d5aeaeba34dfbabfb028a1b808bbca2226d21762811923e5ce2f9290e7ca9d75
---

# AXT, Inc. (AXTI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 28.30 / 64.15 |
| Market Cap | $2.31B (Sweet Spot $2B-$80B: Yes) |
| Price | 35.21 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.571 / 0.324 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.0166 / 1.1261 / 0.903 |
| Primary 0.45d Spread / OI / DTE | 15.38% / 2082 / 51 |
| 25d Skew Norm / 5d Delta | 0.0557 / 0.0778 |
| 25d Call Wing (Spread / OI) | 28.57% / 1654.0 |
| 25d Put Wing (Spread / OI) | 45.71% / 139.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-18 (days: 50, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -24.18 | 41.67% | 3.26 | 0.3678 | 14.23% | -0.277 | 0.293 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $82.77 was 152% above AXTI's recorded price of $32.82 (7 analysts)
- **[medium] `price_sentiment_divergence`:** AXTI price down 3.2% with significantly lower volume (0 vs 6.69M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** AXTI sentiment reads bullish (0.33) while the share price fell 3.7% on Dec 28
<!-- STAGE5_END -->
