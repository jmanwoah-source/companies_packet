---
ticker: WDC
name: "Western Digital Corporation"
pillar: AI_INFRA
tier: GOLDEN
net_score: 78.76
quant_composite_score: 89.38
market_cap: 109343491530.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 17.56
s5_sv_pct: 40.92
s5_dtc: 2.25
s5_pc_vol: 1.073
s5_em_5d_pct: 10.17
s5_div: -0.025
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/golden
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: e6b40d81916577fa891614d5065f1a18ff99f25e9f7a4ee570fe4c5d07f26cef
---

# Western Digital Corporation (WDC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 78.76 / 89.38 |
| Market Cap | $109.34B (Sweet Spot $2B-$80B: No) |
| Price | 292.11 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.026 / 0.121 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6860 / 1.2685 / 0.541 |
| Primary 0.45d Spread / OI / DTE | 32.02% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.0676 / -0.0770 |
| 25d Call Wing (Spread / OI) | 67.78% / 0.0 |
| 25d Put Wing (Spread / OI) | 56.11% / 0.0 |
| Risk Note |  | convexity_gate: spread 32.0%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-03 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 14777 chars / No |
| Primary Risk | No bull traps found. Strong balance sheet, expanding margins, clear HAMR catalyst timeline, and robust cash flow support CALL thesis. |
| Tribunal Summary | Thesis holds. Key risks are execution on HAMR ramp and input cost inflation (DRAM/NAND), but management has value engineering in place. Thin short wing and low liquidity are structural risks, not fundamental traps. No dilution or churn detected. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[SNDK]], [[STX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 17.56 | 40.92% | 2.25 | 1.0733 | 10.17% | -0.0247 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SNDK]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $571.50 sat 76% above WDC's price of $323.20 when this signal was computed (24 analysts)
- **[medium] `price_sentiment_divergence`:** WDC price down 4.2% with lower than average volume (4.44M vs 7.19M average, 0.6x), weak move that may not be sustainable
- **[medium] `mention_anomaly`:** WDC experiencing significant mention volume spike: 57 mentions (2.4σ above its recent baseline)
<!-- STAGE5_END -->
