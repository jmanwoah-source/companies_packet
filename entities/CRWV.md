---
ticker: CRWV
name: "CoreWeave, Inc. Class A Common Stock"
pillar: NEXTGEN_COMPUTE
tier: MIRAGE_SHORT
net_score: -81.43
quant_composite_score: 9.29
market_cap: 24552949876.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "CLEAN_SHORT"
s5_d30: -6.59
s5_sv_pct: 63.21
s5_dtc: 1.15
s5_pc_vol: 0.604
s5_em_5d_pct: 13.61
s5_div: -0.085
s5_wc_mat: null
s5_updated: "2026-12-02"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/note_convexity
- action/clean_short
- signal/skew_extreme
wiki_state_hash: 3c815d8fde2e852ceccdc7f9a91f5eb94c0251617ff11c3719dcda4c9a4e8264
---

# CoreWeave, Inc. Class A Common Stock (CRWV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -81.43 / 9.29 |
| Market Cap | $24.55B (Sweet Spot $2B-$80B: Yes) |
| Price | 44.15 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.037 / 1.006 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.67%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 75% / -10.0 |
| 10-K Corpus / Degraded | 13949 chars / No |
| Primary Risk | Massive $133B backlog and sold-out capacity through 2027 create a fundamental floor. High growth offsets distress metrics, making a 20-30% drop unlikely despite low AltmanZ. |
| Tribunal Summary | Despite AltmanZ 0.03 indicating distress, the company has $133B backlog, 168% YoY revenue growth, and is sold out through 2027. The PUT thesis is invalidated by overwhelming demand and pricing power, creating a severe bear-trap risk for short sellers. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `CLEAN_SHORT` | **Signal Hubs:** [[HUB_SIGNAL_CLEAN_SHORT]]
- **Sympathy Peers:** [[NBIS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -6.59 | 63.21% | 1.15 | 0.6039 | 13.61% | -0.0846 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $112.67 sits 120% above current price $51.03 for CRWV (39 analysts)
- **[medium] `price_sentiment_divergence`:** CRWV price up 6.4% with lower than average volume (50.40M vs 77.15M average, 0.7x), weak move that may not be sustainable
- **[medium] `analyst_called_it`:** CRWV rose 21.4% over the 5 sessions to Nov 30. Arvind Ramnani at Truist Securities raised its price target to $165 on Aug 24, 88 days before the move began. Of the 17 firms that published a price target on CRWV in the 90 days before the move, 3 had revised upward, 12 had revised downward and 2 left targets unchanged.

### SEC Item 1A Risk Diff (10-Q 2026-11-12, mat=0.704)
- [MODIFIED] A description of the risks and uncertainties associated with our business is set forth below. You should carefully consider the risks and uncertainties described below, together with the other informa
- [ADDED] •Our operations require substantial and growing capital expenditures, and we will require additional capital to fund our business and support our growth, and any inability to generate or obtain such c

### Active Narratives
- CoreWeave Seeks $4.3 Billion Six-Year Loan to Fund GPUs for Meta Contract *(sent=0.38461538461538464)*
- CoreWeave Prepares $4.5B GPU-Backed Loan Tied to Meta Contract *(sent=-0.05263157894736842)*
<!-- STAGE5_END -->
