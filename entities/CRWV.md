---
ticker: CRWV
name: "CoreWeave, Inc. Class A Common Stock"
pillar: NEXTGEN_COMPUTE
tier: WATCHLIST
net_score: -86.29
quant_composite_score: 6.86
market_cap: 32126320557.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 5.49
s5_sv_pct: 41.09
s5_dtc: 2.1
s5_pc_vol: 0.523
s5_em_5d_pct: 10.65
s5_div: -0.099
s5_wc_mat: 0.704
s5_updated: "2026-12-25"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/approved
- liquidity/tight
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 82bac4cfacc76e494eed697dd213c5805470bf4b6167a57494686414ad7781b9
---

# CoreWeave, Inc. Class A Common Stock (CRWV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -86.29 / 6.86 |
| Market Cap | $32.13B (Sweet Spot $2B-$80B: Yes) |
| Price | 57.05 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.091 / 1.199 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7847 / 1.0574 / 0.742 |
| Primary 0.45d Spread / OI / DTE | 5.78% / 4957 / 57 |
| 25d Skew Norm / 5d Delta | 0.0747 / -0.1443 |
| 25d Call Wing (Spread / OI) | 4.76% / 19777.0 |
| 25d Put Wing (Spread / OI) | 6.45% / 13915.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (1.35%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 85% / -15.0 |
| 10-K Corpus / Degraded | 15500 chars / No |
| Primary Risk | Severe fundamental turnaround: AltmanZ 0.04 is likely a reporting artifact or temporary due to massive growth phase; actual metrics show fortress demand, $133B backlog, and rising margins. High squeeze risk. |
| Tribunal Summary | PUT thesis is fundamentally broken. Despite low AltmanZ, the 10-K and transcript reveal a hyper-growth monopoly with $133B backlog, rising margins, and sold-out capacity through 2027. This is a classic short-squeeze setup, not a distress play. The 'distress' metrics are misleading for a high-growth infra provider. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[NBIS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.49 | 41.09% | 2.1 | 0.5233 | 10.65% | -0.0985 | 0.704 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[NBIS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $105.68 was 85% above CRWV's recorded price of $57.05 (41 analysts)
- **[medium] `price_sentiment_divergence`:** CRWV price up 2.4% with lower than average volume (27.04M vs 51.77M average, 0.5x), weak move that may not be sustainable
- **[medium] `options_pc_ratio_extreme`:** CRWV put/call volume ratio reached the 96th percentile of its 1-year range (1.38): put activity is unusually heavy relative to this stock's own history.

### SEC Item 1A Risk Diff (10-Q 2026-11-12, mat=0.704)
- [MODIFIED] A description of the risks and uncertainties associated with our business is set forth below. You should carefully consider the risks and uncertainties described below, together with the other informa
- [ADDED] •Our operations require substantial and growing capital expenditures, and we will require additional capital to fund our business and support our growth, and any inability to generate or obtain such c

### Active Narratives
- CoreWeave Prices $3 Billion Stock-and-Warrant Offering at $60 as Jane Street Takes the Deal *(sent=0.13333333333333333)*
- OpenAI revenue stalls at $50 billion, sparking broad AI‑chip sell‑off *(sent=-0.75)*
<!-- STAGE5_END -->
