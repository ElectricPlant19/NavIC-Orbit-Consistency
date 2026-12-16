# Current-day NavIC acquisition and recency experiment

Run `20261216T134629844384Z-fb526b759c` · generated 2026-12-16T13:46:29.844384+00:00

Selected source: https://igs.bkg.bund.de/root_ftp/IGS/BRDC/2026/350/BRDC00WRD_R_20263500000_01D_MN.rnx.gz
SHA-256: `fb526b759c98f9ed175384c31d1e47d447604b4583ca5b678d0f45aaa141a022`. First received: 2026-12-16T13:46:27.249188+00:00.
Server Last-Modified: Wed, 16 Dec 2026 13:10:38 GMT. HTTP status: 200.
4 of 4 present satellites usable at the acquisition check time.

| PRN | Selected toe UTC | Age minutes | Health | URA m | Assessment |
|---|---|---|---|---|---|
| I02 | 2026-12-16T12:50:06.000Z | 56.4 | 0 | 2.0 | Usable under analysis policy |
| I09 | 2026-12-16T11:59:42.000Z | 106.8 | 0 | 2.0 | Usable under analysis policy |
| I10 | 2026-12-16T11:59:42.000Z | 106.8 | 0 | 2.0 | Usable under analysis policy |
| I12 | 2026-12-16T12:50:06.000Z | 56.4 | 0 | 2.0 | Usable under analysis policy |

## Validity and freshness

The filename and HTTP modification time do not establish ephemeris freshness. Records are checked individually for health, URA, issue consistency and absolute toe age. Limit: ±7200 seconds. Basis: Conservative analysis cutoff based on ISRO SPS ICD v1.1 section 6.2.1.3 nominal 2-hour update cadence; this is NOT an ICD fit-interval guarantee.. This remains a conservative **analysis policy**, not a verified ICD fit-interval guarantee. Unusable records are gaps, never extrapolated. Directory bodies, changed raw files and retrieval events are archived with hashes. A 304 response reuses only a checksum-verified archived body. Acquisition reports are also retained immutably under data/acquisitions.

## Controlled retrospective test

Broadcast agreement only. Current file receipt occurred after the retrospective forecast origin; this is not a verified live forecast or an absolute accuracy assessment.

Forecast origin: 2026-12-16T12:45:00.000Z. Common evaluation ends: 2026-12-16T13:45:00.000Z.
The fresh and delayed cohorts use the same 6-hour training length, optimizer and sampling; the delayed cohort's inputs stop 6 hours earlier. Each model is fitted at its own issue epoch and compared over identical later physical epochs. Training excludes records with toc after its cutoff. This controls numerical time leakage, but toc is not a transmission timestamp: the current file was obtained after the retrospective origin, so actual past availability is **unproven**. This is not a live forecast. Standard GP is frozen at the origin and included only when its snapshot receipt and element epoch both precede the origin.

| PRN | Reference epochs | Fresh model holdout RMS km | Delayed model holdout RMS km | Eligible standard GP RMS km | Reduction vs delayed |
|---|---|---|---|---|---|
| I02 | 13 | 0.2027 | — | — | not comparable |
| I09 | 13 | 0.2479 | — | 2.2604 | not comparable |
| I10 | 13 | 0.3948 | — | 1.8970 | not comparable |
| I12 | 13 | — | — | — | not comparable |

These RMS values describe disagreement with valid broadcast trajectories, not absolute accuracy. The cohorts isolate an input-recency scenario; they do not prove universal improvement, calibrated uncertainty or future release validity. Preserve multiple dated snapshots for genuinely prospective validation. Benchmark OMMs are research artifacts and do not replace the daily accepted-model product.
