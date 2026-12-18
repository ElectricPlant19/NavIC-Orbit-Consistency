# Current-day NavIC acquisition and recency experiment

Run `20261218T175522265053Z-59778ae59a` · generated 2026-12-18T17:55:22.265053+00:00

Selected source: https://igs.bkg.bund.de/root_ftp/IGS/BRDC/2026/352/BRDC00WRD_S_20263520000_01D_MN.rnx.gz
SHA-256: `59778ae59adb546d8d9c1b48eb030bf796b6b24f31bbe6f1c4c0779fe9cce232`. First received: 2026-12-18T17:55:19.295562+00:00.
Server Last-Modified: Fri, 18 Dec 2026 17:40:31 GMT. HTTP status: 200.
4 of 5 present satellites usable at the acquisition check time.

| PRN | Selected toe UTC | Age minutes | Health | URA m | Assessment |
|---|---|---|---|---|---|
| I02 | 2026-12-18T17:20:30.000Z | 34.8 | 0 | 2.0 | Usable under analysis policy |
| I09 | 2026-12-18T15:59:42.000Z | 115.6 | 0 | 2.0 | Usable under analysis policy |
| I10 | 2026-12-18T15:59:42.000Z | 115.6 | 0 | 2.0 | Usable under analysis policy |
| I11 | 2026-12-18T12:05:18.000Z | 350.0 | 0 | 8192.0 | broadcast_gap, broadcast_ura_unavailable |
| I12 | 2026-12-18T17:20:30.000Z | 34.8 | 0 | 2.0 | Usable under analysis policy |

## Validity and freshness

The filename and HTTP modification time do not establish ephemeris freshness. Records are checked individually for health, URA, issue consistency and absolute toe age. Limit: ±7200 seconds. Basis: Conservative analysis cutoff based on ISRO SPS ICD v1.1 section 6.2.1.3 nominal 2-hour update cadence; this is NOT an ICD fit-interval guarantee.. This remains a conservative **analysis policy**, not a verified ICD fit-interval guarantee. Unusable records are gaps, never extrapolated. Directory bodies, changed raw files and retrieval events are archived with hashes. A 304 response reuses only a checksum-verified archived body. Acquisition reports are also retained immutably under data/acquisitions.

## Controlled retrospective test

Broadcast agreement only. Current file receipt occurred after the retrospective forecast origin; this is not a verified live forecast or an absolute accuracy assessment.

Forecast origin: 2026-12-18T16:55:00.000Z. Common evaluation ends: 2026-12-18T17:55:00.000Z.
The fresh and delayed cohorts use the same 6-hour training length, optimizer and sampling; the delayed cohort's inputs stop 6 hours earlier. Each model is fitted at its own issue epoch and compared over identical later physical epochs. Training excludes records with toc after its cutoff. This controls numerical time leakage, but toc is not a transmission timestamp: the current file was obtained after the retrospective origin, so actual past availability is **unproven**. This is not a live forecast. Standard GP is frozen at the origin and included only when its snapshot receipt and element epoch both precede the origin.

| PRN | Reference epochs | Fresh model holdout RMS km | Delayed model holdout RMS km | Eligible standard GP RMS km | Reduction vs delayed |
|---|---|---|---|---|---|
| I02 | 13 | 0.2056 | — | — | not comparable |
| I09 | 13 | 0.1294 | 2.5169 | 2.1161 | 94.9% |
| I10 | 13 | 0.4834 | 0.6407 | 1.6263 | 24.5% |
| I11 | 0 | — | — | — | not comparable |
| I12 | 13 | — | — | — | not comparable |

These RMS values describe disagreement with valid broadcast trajectories, not absolute accuracy. The cohorts isolate an input-recency scenario; they do not prove universal improvement, calibrated uncertainty or future release validity. Preserve multiple dated snapshots for genuinely prospective validation. Benchmark OMMs are research artifacts and do not replace the daily accepted-model product.
