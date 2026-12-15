---
ticker: CRWV
name: "CoreWeave, Inc. Class A Common Stock"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -87.22
quant_composite_score: 6.39
market_cap: 22662121664.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 21.41
s5_sv_pct: 48.79
s5_dtc: 1.49
s5_pc_vol: 0.979
s5_em_5d_pct: 14.91
s5_div: -0.016
s5_wc_mat: 0.704
s5_updated: "2026-12-15"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: c57b2b77f7a6cdad8e20f4800d9af65eeabb3c9158374e7159ca05c4786e5c36
---

# CoreWeave, Inc. Class A Common Stock (CRWV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -87.22 / 6.39 |
| Market Cap | $22.66B (Sweet Spot $2B-$80B: Yes) |
| Price | 40.75 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.048 / 1.188 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0165 / 1.2947 / 0.785 |
| Primary 0.45d Spread / OI / DTE | 2.90% / 7675 / 31 |
| 25d Skew Norm / 5d Delta | 0.1281 / 0.0259 |
| 25d Call Wing (Spread / OI) | 4.14% / 2556.0 |
| 25d Put Wing (Spread / OI) | 8.28% / 34257.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.65%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 85% / -15.0 |
| 10-K Corpus / Degraded | 15500 chars / No |
| Primary Risk | Severe fundamental turnaround: AltmanZ 0.04 is likely a reporting artifact or temporary due to massive growth phase; actual metrics show fortress demand, $133B backlog, and rising margins. High squeeze risk. |
| Tribunal Summary | PUT thesis is fundamentally broken. Despite low AltmanZ, the 10-K and transcript reveal a hyper-growth monopoly with $133B backlog, rising margins, and sold-out capacity through 2027. This is a classic short-squeeze setup, not a distress play. The 'distress' metrics are misleading for a high-growth infra provider. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[NBIS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 21.41 | 48.79% | 1.49 | 0.979 | 14.91% | -0.0164 | 0.704 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[NBIS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $108.10 was 173% above CRWV's recorded price of $39.55 (41 analysts)
- **[medium] `options_skew_extreme`:** CRWV 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** CRWV price down 2.9% with significantly lower volume (0 vs 53.30M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-12, mat=0.704)
- [MODIFIED] A description of the risks and uncertainties associated with our business is set forth below. You should carefully consider the risks and uncertainties described below, together with the other informa
- [ADDED] •Our operations require substantial and growing capital expenditures, and we will require additional capital to fund our business and support our growth, and any inability to generate or obtain such c

### Active Narratives
- CoreWeave Prices $3 Billion Stock-and-Warrant Offering at $60 as Jane Street Takes the Deal *(sent=0.13333333333333333)*
- OpenAI revenue stalls at $50 billion, sparking broad AI‑chip sell‑off *(sent=-0.75)*
<!-- STAGE5_END -->
