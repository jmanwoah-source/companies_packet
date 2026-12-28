---
ticker: SIMO
name: "Silicon Motion Technology Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 68.51
quant_composite_score: 84.26
market_cap: 5183290744.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -30.4
s5_sv_pct: 54.07
s5_dtc: 2.55
s5_pc_vol: 0.803
s5_em_5d_pct: 9.01
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-28"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 51f8ba8dbf55aace7cf79cb062782e205ca7d8b742b6c057ff07759b6abdea33
---

# Silicon Motion Technology Corporation (SIMO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 68.51 / 84.26 |
| Market Cap | $5.18B (Sweet Spot $2B-$80B: Yes) |
| Price | 154.47 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.909 / 0.196 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7325 / 0.8144 / 0.899 |
| Primary 0.45d Spread / OI / DTE | 53.23% / 1 / 53 |
| 25d Skew Norm / 5d Delta | 0.0879 / -0.1178 |
| 25d Call Wing (Spread / OI) | 91.73% / 0.0 |
| 25d Put Wing (Spread / OI) | 55.74% / 4.0 |
| Risk Note |  | convexity_gate: spread 53.2%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 36, tag: CLEAN_WINDOW)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | FAIL / 60% / -8.0 |
| 10-K Corpus / Degraded | 5115 chars / No |
| Primary Risk | Transcript lacks all operational data (guidance/Q&A), rendering it useless for 30-60 DTE thesis validation. High analyst target divergence (+128%) creates severe valuation trap risk. |
| Tribunal Summary | Transcript is empty of substance (no Q&A/guidance). Bullish thesis relies on external analyst divergence (+128% target) rather than internal fundamentals. High risk of mean reversion if no catalyst emerges. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -30.4 | 54.07% | 2.55 | 0.803 | 9.01% | None | None |

### PRO Anomalies
- **[medium] `short_interest_spike`:** Short interest in SIMO rose 44% to 1.90M shares (~2.6 days to cover)
- **[medium] `analyst_target_divergence`:** Analyst mean target $361.27 was 133% above SIMO's recorded price of $154.47 (11 analysts)
- **[high] `volume_drop_anomaly`:** SIMO shows unusual volume drop: 188.37K vs 664.55K average (0.3x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
