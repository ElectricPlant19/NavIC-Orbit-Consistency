# Current-day NavIC acquisition and recency experiment

Run `20261217T163214189570Z-143f4030a7` · generated 2026-12-17T16:32:14.189570+00:00

Selected source: https://igs.bkg.bund.de/root_ftp/IGS/BRDC/2026/351/BRDC00WRD_S_20263510000_01D_MN.rnx.gz
SHA-256: `143f4030a7945dd9138f80df3cb267690aefe9d93b597e035fd9b2f45bd67a4b`. First received: 2026-12-17T16:32:11.098935+00:00.
Server Last-Modified: Thu, 17 Dec 2026 16:24:40 GMT. HTTP status: 200.
3 of 5 present satellites usable at the acquisition check time.

| PRN | Selected toe UTC | Age minutes | Health | URA m | Assessment |
|---|---|---|---|---|---|
| I02 | 2026-12-17T10:50:06.000Z | 342.1 | 0 | 2.0 | broadcast_gap |
| I09 | 2026-12-17T15:59:42.000Z | 32.5 | 0 | 2.0 | Usable under analysis policy |
| I10 | 2026-12-17T15:59:42.000Z | 32.5 | 0 | 2.0 | Usable under analysis policy |
| I11 | 2026-12-17T06:35:42.000Z | 596.5 | 0 | 8192.0 | broadcast_gap, broadcast_ura_unavailable |
| I12 | 2026-12-17T15:05:18.000Z | 86.9 | 0 | 2.0 | Usable under analysis policy |

## Validity and freshness

The filename and HTTP modification time do not establish ephemeris freshness. Records are checked individually for health, URA, issue consistency and absolute toe age. Limit: ±7200 seconds. Basis: Conservative analysis cutoff based on ISRO SPS ICD v1.1 section 6.2.1.3 nominal 2-hour update cadence; this is NOT an ICD fit-interval guarantee.. This remains a conservative **analysis policy**, not a verified ICD fit-interval guarantee. Unusable records are gaps, never extrapolated. Directory bodies, changed raw files and retrieval events are archived with hashes. A 304 response reuses only a checksum-verified archived body. Acquisition reports are also retained immutably under data/acquisitions.

## Controlled retrospective test

Broadcast agreement only. Current file receipt occurred after the retrospective forecast origin; this is not a verified live forecast or an absolute accuracy assessment.

Forecast origin: 2026-12-17T15:30:00.000Z. Common evaluation ends: 2026-12-17T16:30:00.000Z.
The fresh and delayed cohorts use the same 6-hour training length, optimizer and sampling; the delayed cohort's inputs stop 6 hours earlier. Each model is fitted at its own issue epoch and compared over identical later physical epochs. Training excludes records with toc after its cutoff. This controls numerical time leakage, but toc is not a transmission timestamp: the current file was obtained after the retrospective origin, so actual past availability is **unproven**. This is not a live forecast. Standard GP is frozen at the origin and included only when its snapshot receipt and element epoch both precede the origin.

| PRN | Reference epochs | Fresh model holdout RMS km | Delayed model holdout RMS km | Eligible standard GP RMS km | Reduction vs delayed |
|---|---|---|---|---|---|
| I02 | 0 | — | — | — | not comparable |
| I09 | 13 | 0.1057 | 2.7732 | 2.3553 | 96.2% |
| I10 | 13 | 0.4998 | 1.0422 | 1.7141 | 52.0% |
| I11 | 0 | — | — | — | not comparable |
| I12 | 13 | — | — | — | not comparable |

These RMS values describe disagreement with valid broadcast trajectories, not absolute accuracy. The cohorts isolate an input-recency scenario; they do not prove universal improvement, calibrated uncertainty or future release validity. Preserve multiple dated snapshots for genuinely prospective validation. Benchmark OMMs are research artifacts and do not replace the daily accepted-model product.
