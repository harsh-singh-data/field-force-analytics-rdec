# R-DEC field-force analytics

R-DEC field force: GPS travel pay, geofenced beats, route optimisation and claim audits for 200+ reps

> Case study. The work was done at Sundrop Brands; code and data belong to the company, so this repo covers the problem, the design and the results.

**Stack:** Python, PostgreSQL, field-force app API (GPS check-ins), Google road distances via browser automation, OR-Tools, geospatial analysis

## The problem
Field sales reps (R-DECs and BDEs) claim travel pay every day. Claims were checked by hand, beats were defined on paper, and nobody could say whether a rep actually visited the shops they billed. I built the data and rules to price travel fairly and flag what needs a human look.

## How it works
```mermaid
flowchart LR
  A[Field app check-ins<br/>phone GPS per call] --> B[Daily pull D+1]
  S[(Shop pins<br/>beat lists)] --> G[Geofence beats<br/>90% circles]
  B --> R{Rules engine<br/>300 m shop rule<br/>HQ / Ex-HQ / OS class}
  G --> R
  K[Road km<br/>2-opt + Or-opt routes<br/>Google two-wheeler km] --> R
  R --> P[Travel pay per rep-day]
  R --> H[Held days + map review]
```

<!--AUTO-->
## Results
- Priced travel pay for **204 field reps (₹11.9 L/month)** from **GPS check-ins**, holding **21% of suspect days** for review, by building an R-DEC expense calculator
- Checked **182 reps' travel claims every morning (D+1)** by automating the **Bizom check-in pull and rules engine** on the VM; ran the **22-R-DEC sign-in / sign-off pilot** audit (66 rep-days in week 1: 5 missed sign-offs, 9 sign-ins >10 km from HQ; then **154 rep-days (8-14 Dec)** priced at a 20 km HQ limit + 10% km levy, **₹22.4k TA+DA**, 15 days re-classed HQ -> Ex-HQ; week 2 (15-20 Dec, 132 rep-days) **₹14.7k TA+DA** at a 32.5 km HQ limit after refreshing the **402k-outlet Bizom master** that had gone stale since 30 Oct; full pilot 8-28 Dec for **45 reps (22 R-DEC + 23 ARS), 945 rep-days**, priced at **₹89.0k TA+DA** with 286 already-issued rows matching exactly; R-DEC pilot closed out to 31 Dec: **528 rep-days, ₹66.5k TA+DA**, all 462 issued rows unchanged)
- Matched **OR-Tools within 1% on 308 of 311 days** by writing a **2-opt + Or-opt route solver** that prices all-India R-DEC beats in **36 s**
- Flagged **2,108 off-site calls on 286 of 450 rep-days** (20 top claimers) by mapping each call's phone GPS against the shop pin, with a **300 m rule** and **81 Google walking-distance checks** that caught **38 extra** calls a straight line missed
- Showed a flagged rep at **93% phone-only calls (20 of 21 days held)** vs a model rep at **99% GPS-verified** in a map-based movement review
- Modelled **per-km travel pay for 20 reps** on **770+ Google two-wheeler road-km lookups** in a shareable simulator
- Tested the bus-stand TA rule on the **top 20 October claims (₹2.24 L in fares)**; rule pays **₹31,740 Ex-HQ + 97 OS days** of fares and exposed a daily-return flaw on **29 back-to-back outstation days**
- Located **2,087 outlets in 54 beats** (38 strays flagged) by **geofencing beats** with 90% circles
- Measured **15,907 within-territory beat pairs for 387 Del Monte sales reps** on Google two-wheeler road km by building a browser route scraper that packs up to **9 legs per Google route** (about 3x the single-pair speed, ~240 pairs/min) and checks every leg against the route total, ending with **0 pairs missing**
- Built a **beat-level Beat Analytics Reckoner** for **918 outlet-visiting field staff**, refreshed **monthly**, producing **8,476 downloadable A4 beat reports** (full build in **45 min**, 0 failures) plus a **43-second AI-voiced (Hindi TTS) training video built from real phone screenshots** and a **mobile card layout** so field staff can download on phones (one card per beat) with **beat coverage, UPO, 300 m geo-compliance and POB (LM vs L3M)**, a **guard that blocks publishing when any month's geo data is under 90% filled**, and a **peer-based must-sell engine** over **2.0M outlet x SKU rows** (outlets classed A-D inside each beat; each outlet gets the top 2 SKUs its class peers buy that it has not ordered this month) and **beat-level drill-down** on Pulse (type-to-search Region > Area > Territory > Beat > EFF filters over **7,822 beats**, per-beat performance + beat-only PDF); earlier built **257 Sales Officer team pages** (SO PDF **11 MB -> 0.3 MB**, 257 rendered in **under 4 min**), (profile + punch-in photo, work timings, UPO / geo-compliance / order value L3M vs LM, A-D outlet classes, beat table, per-outlet must-sell cards) from **1.38M Bizom calls** joined to Oracle HR for age/tenure, built on the VM in **under 6 minutes** and served on Pulse with area/region-scoped downloads for **58 ASMs, RSMs and heads** *(in progress)*
- Classified **3,504 beats of 391 Del Monte BDEs** (GT/FS + SAMT/DM) into HQ / Ex-HQ / OS and mapped **4,826 OS-to-other-beat road distances for 450 OS beats** (car-pool / overnight trips; median nearest other beat 14.7 km vs 147.5 km from HQ), then classified **3,368 beats of 223 Sundrop R-DECs** (HQ 1,474 / Ex-HQ 1,151 / OS 741) from HQ bus stands matched to Bizom attendance spots, on **~10,200 Google two-wheeler road-km lookups** run in parallel browser workers; extended the same distance master to **23 ARS reps (200 beats, 11.8k outlets)**, 185 HQ / 15 Ex-HQ, on 234 more road-km lookups
<!--/AUTO-->
