---
ticker: APLD
name: "Applied Digital Corp."
pillar: AI_INFRA
tier: MIRAGE_SHORT
net_score: -78.84
quant_composite_score: 10.58
market_cap: 3928008949.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 52.64
s5_sv_pct: 43.18
s5_dtc: 2.33
s5_pc_vol: 0.708
s5_em_5d_pct: 13.54
s5_div: 0.076
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 4c1be017c5419c39f9fc75b4d821ba725bdadd2da282f3031c53d3cd2bcfc399
---

# Applied Digital Corp. (APLD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -78.84 / 10.58 |
| Market Cap | $3.93B (Sweet Spot $2B-$80B: Yes) |
| Price | 12.99 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.172 / 1.080 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9911 / 1.4911 / 0.665 |
| Primary 0.45d Spread / OI / DTE | 51.80% / 2 / 49 |
| 25d Skew Norm / 5d Delta | 0.2200 / 0.0650 |
| 25d Call Wing (Spread / OI) | 196.83% / 4.0 |
| 25d Put Wing (Spread / OI) | 83.40% / 10.0 |
| Risk Note |  | convexity_gate: spread 51.8%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-06 (days: 33, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: DTCR (2.35%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 35% / +2.5 |
| 10-K Corpus / Degraded | 13894 chars / No |
| Primary Risk | Moderate risk: CEO highlights bond market challenges and refinancing needs, suggesting liquidity pressure despite high demand. |
| Tribunal Summary | Low AltmanZ (0.46) confirms distress thesis. However, CEO explicitly notes bond market challenges and reliance on refinancing, introducing liquidity risk that could support stock if debt is restructured favorably. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 52.64 | 43.18% | 2.33 | 0.708 | 13.54% | 0.076 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $54.31 was 235% above APLD's $16.17 price on Dec 4 (16 analysts)
- **[medium] `options_pc_ratio_extreme`:** APLD put/call volume ratio reached the 98th percentile of its 1-year range (0.71): put activity is unusually heavy relative to this stock's own history.
- **[medium] `analyst_called_it`:** APLD rose 28.4% over the 5 sessions to Dec 2. Eric Luebchow at Wells Fargo raised its price target to $55 on Oct 8, 47 days before the move began. Of the 6 firms that published a price target on APLD in the 90 days before the move, 2 had revised upward, 2 had revised downward and 2 left targets unchanged.

### Active Narratives
- Applied Digital Signs $5.4 Billion, 18-Year AI Data Center Lease With Investment-Grade Hyperscaler; Shares Close Up 20% *(sent=1.0)*
- Applied Digital Q1 2027 Revenue Soars 322% as Data‑Center Demand Fuels Earnings Beat *(sent=0.6111111111111112)*
<!-- STAGE5_END -->
