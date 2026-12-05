---
ticker: CRWV
name: "CoreWeave, Inc. Class A Common Stock"
pillar: NEXTGEN_COMPUTE
tier: MIRAGE_SHORT
net_score: -85.99
quant_composite_score: 7.01
market_cap: 26660665866.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 27.55
s5_sv_pct: 46.34
s5_dtc: 1.15
s5_pc_vol: 0.685
s5_em_5d_pct: 13.13
s5_div: -0.053
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 81c90f229552d699097f85ea73fdb98191df7b4f6aa329643d8986f7e53b96cc
---

# CoreWeave, Inc. Class A Common Stock (CRWV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -85.99 / 7.01 |
| Market Cap | $26.66B (Sweet Spot $2B-$80B: Yes) |
| Price | 47.94 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.016 / 1.115 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0197 / 1.5137 / 0.674 |
| Primary 0.45d Spread / OI / DTE | 40.40% / 1 / 49 |
| 25d Skew Norm / 5d Delta | 0.1972 / 0.0419 |
| 25d Call Wing (Spread / OI) | 51.74% / 0.0 |
| 25d Put Wing (Spread / OI) | 49.36% / 5.0 |
| Risk Note |  | convexity_gate: spread 40.4%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.75%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 85% / -15.0 |
| 10-K Corpus / Degraded | 15500 chars / No |
| Primary Risk | Severe fundamental turnaround: AltmanZ 0.04 is likely a reporting artifact or temporary due to massive growth phase; actual metrics show fortress demand, $133B backlog, and rising margins. High squeeze risk. |
| Tribunal Summary | PUT thesis is fundamentally broken. Despite low AltmanZ, the 10-K and transcript reveal a hyper-growth monopoly with $133B backlog, rising margins, and sold-out capacity through 2027. This is a classic short-squeeze setup, not a distress play. The 'distress' metrics are misleading for a high-growth infra provider. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[NBIS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 27.55 | 46.34% | 1.15 | 0.6851 | 13.13% | -0.0532 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[NBIS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $111.23 was 103% above CRWV's $54.62 price on Dec 4 (40 analysts)
- **[medium] `price_sentiment_divergence`:** CRWV price up 4.8% with lower than average volume (46.58M vs 64.19M average, 0.7x), weak move that may not be sustainable
- **[medium] `analyst_called_it`:** CRWV rose 22.3% over the 5 sessions to Dec 2. Northland Securities raised its price target to $200 on Oct 7, 48 days before the move began. Of the 16 firms that published a price target on CRWV in the 90 days before the move, 2 had revised upward, 12 had revised downward and 2 left targets unchanged.

### SEC Item 1A Risk Diff (10-Q 2026-11-12, mat=0.704)
- [MODIFIED] A description of the risks and uncertainties associated with our business is set forth below. You should carefully consider the risks and uncertainties described below, together with the other informa
- [ADDED] •Our operations require substantial and growing capital expenditures, and we will require additional capital to fund our business and support our growth, and any inability to generate or obtain such c

### Active Narratives
- OpenAI revenue stalls at $50 billion, sparking broad AI‑chip sell‑off *(sent=-0.75)*
- CoreWeave Seeks $4.3 Billion Six-Year Loan to Fund GPUs for Meta Contract *(sent=0.38461538461538464)*
<!-- STAGE5_END -->
