---
ticker: CRWV
name: "CoreWeave, Inc. Class A Common Stock"
pillar: NEXTGEN_COMPUTE
tier: WATCHLIST
net_score: -87.26
quant_composite_score: 6.37
market_cap: 32126320557.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -45.8
s5_sv_pct: 40.72
s5_dtc: 2.1
s5_pc_vol: 0.954
s5_em_5d_pct: 11.55
s5_div: 0.059
s5_wc_mat: 0.704
s5_updated: "2026-12-30"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/approved
- liquidity/normal
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 3280066c9c8b2d2a1273b92ea7964de4044995b41013877ca7406c205b87e722
---

# CoreWeave, Inc. Class A Common Stock (CRWV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -87.26 / 6.37 |
| Market Cap | $32.13B (Sweet Spot $2B-$80B: Yes) |
| Price | 57.05 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.043 / 1.185 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8681 / 1.0278 / 0.845 |
| Primary 0.45d Spread / OI / DTE | 10.53% / 6272 / 51 |
| 25d Skew Norm / 5d Delta | 0.0935 / 0.0188 |
| 25d Call Wing (Spread / OI) | 3.90% / 26337.0 |
| 25d Put Wing (Spread / OI) | 3.12% / 10064.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-25 (days: 57, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[NBIS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -45.8 | 40.72% | 2.1 | 0.9535 | 11.55% | 0.0587 | 0.704 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $105.68 was 87% above CRWV's recorded price of $56.46 (41 analysts)
- **[medium] `price_sentiment_divergence`:** CRWV price down 2.3% with significantly lower volume (0 vs 49.52M average, 0.0x), weak move that may not be sustainable
- **[high] `company_kpi_trend`:** CRWV: Active Power (Approximate MW) up 188.1% year over year, Q3 2025 to Q3 2026 (favorable)

### SEC Item 1A Risk Diff (10-Q 2026-11-12, mat=0.704)
- [MODIFIED] A description of the risks and uncertainties associated with our business is set forth below. You should carefully consider the risks and uncertainties described below, together with the other informa
- [ADDED] •Our operations require substantial and growing capital expenditures, and we will require additional capital to fund our business and support our growth, and any inability to generate or obtain such c

### Active Narratives
- CoreWeave Prices $3 Billion Stock-and-Warrant Offering at $60 as Jane Street Takes the Deal *(sent=0.13333333333333333)*
- OpenAI revenue stalls at $50 billion, sparking broad AI‑chip sell‑off *(sent=-0.75)*
<!-- STAGE5_END -->
