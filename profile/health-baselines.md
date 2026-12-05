# Health Baselines — Point-in-Time Snapshots

> Append-only record of Apple Health export snapshots. Unlike `health-metrics.md` (which is overwritten on each export), this file accumulates all historical readings for trend comparison over months/years.
>
> Updated automatically by `scripts/parse_apple_health.py`. Do not delete rows.

---

## How to Read This File

Each row is a 30-day average at the time of the export. Use this to compare across phases, before/after interventions, and year-over-year.

---

## Snapshot History

| Export date | Phase context | Weight (scale) | Sleep (total) | REM | Core | Deep | Resp rate | SpO2 | Wrist temp | Resting HR | HRV (SDNN) | VO2 Max | Steps/day | Active kcal/day |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-04-12 | Pre-phase / Randox baseline | 85.8 kg (13 Apr start) | 7.2 hrs | — | — | — | — | — | — | 59.6 bpm | 53.0 ms | 32.89 | 7,292 | 595 kcal |
| 2026-05-05 | Phase 1 day 22 (82.9 kg 7d avg) | 83.5 kg (daily) | 7.4 hrs | 2.1 hrs | 4.0 hrs | 0.6 hrs | 16.4 br/min | 96.8% | 36.0 °C | 56.3 bpm | 53.6 ms | 35.45 | 8,138 | 717 kcal |
| 2026-05-12 | Phase 1 day 29 | 81.6 kg (daily) | 7.6 hrs | 2.3 hrs | 4.3 hrs | 0.6 hrs | 16.2 br/min | 96.8% | 36.0 °C | 55.0 bpm | 54.5 ms | 36.6 | 8072.5 | 758.4 kcal |
| 2026-05-17 | Phase 1 day 34 | 80.7 kg (daily) | 7.6 hrs | 2.3 hrs | 4.3 hrs | 0.6 hrs | 16.0 br/min | 96.8% | 36.0 °C | 54.4 bpm | 54.5 ms | 36.73 | 8799.3 | 830.6 kcal |
| 2026-05-26 | Phase 1 day 43 — 6-week TDEE validation | 79.8 kg (daily) | 7.7 hrs | 2.2 hrs | 4.3 hrs | 0.6 hrs | 16.1 br/min | 96.8% | 35.9 °C | 54.6 bpm | 55.9 ms | 37.74 | 8862.8 | 846.8 kcal |
| 2026-06-04 | Phase 1 end (99 cm waist) | 79.0 kg (daily) | 7.7 hrs | 2.3 hrs | 4.5 hrs | 0.6 hrs | 15.9 br/min | 96.8% | 35.9 °C | 53.8 bpm | 57.8 ms | 37.98 | 9365.1 | 845.8 kcal |
| 2026-06-16 | Maintenance week 2 (waist 100 cm) | 79.7 kg (daily) | 7.5 hrs | 2.1 hrs | 4.0 hrs | 0.5 hrs | 16.3 br/min | 96.9% | 35.8 °C | 55.2 bpm | 58.9 ms | 37.98 | 9327.2 | 761.2 kcal |
| 2026-07-15 | Phase 2 Bali cut day 9 (waist 100 cm) | 78.7 kg (daily) / 79.5 kg 7d avg | 6.4 hrs | 1.0 hrs | 2.6 hrs | 0.2 hrs | 16.2 br/min | 97.3% | 35.8 °C | 55.5 bpm | 55.4 ms | 37.98 | 2413.0 ⚠️ | 291.4 kcal ⚠️ |
| 2026-08-04 | Phase 2 day 29 (97 cm waist) | 76.4 kg (daily) / 76.7 kg 7d avg | 7.3 hrs | 1.7 hrs | 4.0 hrs | 0.5 hrs | 16.0 br/min | 96.7% | 35.6 °C | 54.3 bpm | 54.4 ms | 37.72 | 8597.1 | 735.5 kcal |
| 2026-08-20 | Phase 2 day 45 (96 cm waist) | 74.7 kg (daily) / 75.5 kg 7d avg | 7.1 hrs | 1.8 hrs | 3.7 hrs | 0.6 hrs | 15.7 br/min | 96.7% | 35.6 °C | 52.7 bpm | 57.6 ms | 37.51 | 8553.5 | 706.5 kcal |
| 2026-09-05 | Bali refeed day 8 (95 cm waist) — highest HRV on record | 74.4 kg (daily) / 75.3 kg phase mean | 6.9 hrs | 1.7 hrs | 3.5 hrs | 0.5 hrs | 15.7 br/min | 96.8% | 35.7 °C | 53.1 bpm | 60.1 ms | 37.89 | 8553.6 | 670.5 kcal |
| 2026-12-05 | Maintenance day 68. Activity collapse: steps −43% and active kcal −40% vs 5 Sep (weather + lax training, Mathew's own account). Resting HR +5.5 bpm and HRV −3.4 ms vs the Sep peak, though both improving over the last 30d vs 90d. Sleep materially better (+0.6 hrs). Cold in late Oct. | 77.0 kg (7-reading avg 23 Nov–2 Dec) | 7.5 hrs | 2.1 hrs | 4.5 hrs | 0.5 hrs | 15.0 br/min | 96.7% | 36.0 °C | 58.6 bpm | 56.7 ms | 37.48 | 4901.7 | 405.2 kcal |
---

## Notable Deltas (Apr 12 → May 5, 23 days)

| Metric | Apr 12 | May 5 | Change | Interpretation |
|---|---|---|---|---|
| Resting HR | 59.6 bpm | 56.3 bpm | **−3.3 bpm** | Strong cardiovascular adaptation from training |
| HRV (SDNN) | 53.0 ms | 53.6 ms | +0.6 ms | Stable — not stressed despite deficit |
| VO2 Max | 32.89 | 35.45 | **+2.56** | Weight loss (kg denominator) + real fitness gain |
| Steps/day | 7,292 | 8,138 | **+846** | Phase driving more movement |
| Active kcal/day | 595 | 717 | **+122 kcal** | Higher activity, more exercise sessions |

---

## Blood Pressure History

> White coat effect confirmed — always use readings 3–4 of a series. Single readings are unreliable for this individual.

### Protocol
- Home cuff, seated, ~2–3 min between readings
- Take 4 readings; use readings 3–4 as the true resting estimate
- UK NICE home hypertension threshold: ≥135/85 (settled readings)

### Reading Log

| Date | Setting | R1 | R2 | R3 | R4 | **Settled avg (R3–4)** | Notes |
|---|---|---|---|---|---|---|---|
| 17 Apr 2026 | Randox clinic | ~140/? | **127/76** | — | — | **~127/76** | 2-reading session; R1 white coat spike, R2 settled. Fasted 13 hrs, 09:10. |
| 5 May 2026 | Home | 141/85 | 146/69 | 129/71 | 127/70 | **128/71** | Phase 1 day 22. Afternoon. White coat effect persists at home for R1–2. Large diastolic swing R1→R2 (85→69) = cuff repositioning artefact. |

### Target / Alert Thresholds

| Threshold | Value | Action |
|---|---|---|
| Normal (target) | <125/80 settled | No action |
| Monitor | 125–130 / 80–85 settled | Recheck within 2 weeks |
| Flag to GP | ≥130/85 settled on 2+ occasions | Book appointment; review minoxidil dose |
| Urgent | ≥160/100 any reading | Same-day GP contact |

---

## Planned Future Snapshots

| Target date | Context |
|---|---|
| ~7 Jun 2026 | End of Phase 1 (Italy trip). Compare post-cut vs pre-cut baseline. |
| ~5 Jul 2026 | End of maintenance month. Confirm recovery of resting HR / HRV / VO2 after refeeding. |
| ~12 Sep 2026 | End of Phase 2 (Bali). Full phase comparison. |
