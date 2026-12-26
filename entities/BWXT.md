---
ticker: BWXT
name: "BWX Technologies, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -10.71
quant_composite_score: 44.65
market_cap: 12923734037.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.55
s5_sv_pct: 68.84
s5_dtc: 3.08
s5_pc_vol: 1.106
s5_em_5d_pct: 5.29
s5_div: -0.394
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/defense
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
wiki_state_hash: 6fd87e48bbb9ec4fbd17390567e0ab374ce7ed55e58c745dcd61d780b98f4aed
---

# BWX Technologies, Inc. (BWXT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -10.71 / 44.65 |
| Market Cap | $12.92B (Sweet Spot $2B-$80B: Yes) |
| Price | 141.05 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.453 / 0.544 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4003 / 0.3896 / 1.027 |
| Primary 0.45d Spread / OI / DTE | 10.67% / 854 / 57 |
| 25d Skew Norm / 5d Delta | 0.0527 / 0.0677 |
| 25d Call Wing (Spread / OI) | 15.38% / 118.0 |
| 25d Put Wing (Spread / OI) | 25.00% / 150.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-22 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (2.10%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-06T22:37Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 35% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Customer Concentration | 68.0% |
| Primary Risk | The primary structural risk is the 68% reliance on U.S. Government contracts subject to annual Congressional appropriations and potential termination for convenience, which creates a binary funding risk that cannot be fully de-risked by backlog due to the political nature of the funding source. |
| Tribunal Summary | BWXT's long thesis is structurally tethered to the U.S. federal budget, with 68% of revenue derived from government contracts that are subject to annual appropriation and termination for convenience. While the company reports a strong Altman Z-score (6.74) and positive gross margin momentum (+139 bps QoQ), the lack of a PSFV carveout (0.0976) indicates that the current growth is not sufficiently decoupled from share count growth to justify a 'fortress' rating against dilution risks. The 0.18% YoY share count increase is minimal, but the absence of a documented backlog-to-revenue ratio in the p |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.55 | 68.84% | 3.08 | 1.1061 | 5.29% | -0.3938 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $194.51 was 37% above BWXT's recorded price of $141.05 (15 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on BWXT surged to 33% of volume, well above its 20-day avg of 19%
- **[high] `volume_drop_anomaly`:** BWXT shows unusual volume drop: 331.73K vs 1.20M average (0.3x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
