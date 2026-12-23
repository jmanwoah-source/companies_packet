---
ticker: AXTI
name: "AXT, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 33.06
quant_composite_score: 66.53
market_cap: 2709075308.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 10.53
s5_sv_pct: 40.62
s5_dtc: 1.61
s5_pc_vol: 0.819
s5_em_5d_pct: 14.02
s5_div: 0.182
s5_wc_mat: 0.293
s5_updated: "2026-12-23"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: f9aa2793c046ce2d750ece8622b7fc09f12554a440e26b3cb21150784bd9a46d
---

# AXT, Inc. (AXTI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 33.06 / 66.53 |
| Market Cap | $2.71B (Sweet Spot $2B-$80B: Yes) |
| Price | 41.22 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.694 / 0.402 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0036 / 1.3723 / 0.731 |
| Primary 0.45d Spread / OI / DTE | 17.39% / 2198 / 58 |
| 25d Skew Norm / 5d Delta | 0.0421 / 0.0090 |
| 25d Call Wing (Spread / OI) | 64.94% / 1394.0 |
| 25d Put Wing (Spread / OI) | 28.00% / 639.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-18 (days: 57, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.53 | 40.62% | 1.61 | 0.8194 | 14.02% | 0.1825 | 0.293 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $82.77 was 139% above AXTI's recorded price of $34.58 (7 analysts)
- **[medium] `short_interest_spike`:** Short interest in AXTI rose 24% to 17.93M shares (29.2% of float, ~1.6 days to cover)
- **[medium] `mentions_3std_deviation`:** AXTI Mentions is significantly above, 3.5 standard deviations above baseline (current: 24.00, baseline: 7.07)
<!-- STAGE5_END -->
