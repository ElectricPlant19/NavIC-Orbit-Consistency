# Current-day NavIC acquisition and recency experiment

Run `20261220T160820906175Z-6806687dc1` · generated 2026-12-20T16:08:20.906175+00:00

Selected source: https://igs.bkg.bund.de/root_ftp/IGS/BRDC/2026/354/BRDC00WRD_S_20263540000_01D_MN.rnx.gz
SHA-256: `6806687dc11802ae3940cae7f2966484156a414e5208786c6aebc400dddc6545`. First received: 2026-12-20T16:08:18.172704+00:00.
Server Last-Modified: Sun, 20 Dec 2026 15:55:40 GMT. HTTP status: 200.
2 of 4 present satellites usable at the acquisition check time.

| PRN | Selected toe UTC | Age minutes | Health | URA m | Assessment |
|---|---|---|---|---|---|
| I02 | 2026-12-20T15:35:42.000Z | 32.6 | 0 | 2.0 | Usable under analysis policy |
| I09 | 2026-12-20T13:59:42.000Z | 128.6 | 0 | 2.0 | broadcast_gap |
| I11 | 2026-12-20T11:50:06.000Z | 258.2 | 0 | 8192.0 | broadcast_gap, broadcast_ura_unavailable |
| I12 | 2026-12-20T15:35:42.000Z | 32.6 | 0 | 2.0 | Usable under analysis policy |

## Validity and freshness

The filename and HTTP modification time do not establish ephemeris freshness. Records are checked individually for health, URA, issue consistency and absolute toe age. Limit: ±7200 seconds. Basis: Conservative analysis cutoff based on ISRO SPS ICD v1.1 section 6.2.1.3 nominal 2-hour update cadence; this is NOT an ICD fit-interval guarantee.. This remains a conservative **analysis policy**, not a verified ICD fit-interval guarantee. Unusable records are gaps, never extrapolated. Directory bodies, changed raw files and retrieval events are archived with hashes. A 304 response reuses only a checksum-verified archived body. Acquisition reports are also retained immutably under data/acquisitions.

## Controlled retrospective test

Broadcast agreement only. Current file receipt occurred after the retrospective forecast origin; this is not a verified live forecast or an absolute accuracy assessment.

Forecast origin: 2026-12-20T15:05:00.000Z. Common evaluation ends: 2026-12-20T16:05:00.000Z.
The fresh and delayed cohorts use the same 6-hour training length, optimizer and sampling; the delayed cohort's inputs stop 6 hours earlier. Each model is fitted at its own issue epoch and compared over identical later physical epochs. Training excludes records with toc after its cutoff. This controls numerical time leakage, but toc is not a transmission timestamp: the current file was obtained after the retrospective origin, so actual past availability is **unproven**. This is not a live forecast. Standard GP is frozen at the origin and included only when its snapshot receipt and element epoch both precede the origin.

| PRN | Reference epochs | Fresh model holdout RMS km | Delayed model holdout RMS km | Eligible standard GP RMS km | Reduction vs delayed |
|---|---|---|---|---|---|
| I02 | 13 | 0.5440 | 7.0532 | — | 92.3% |
| I09 | 11 | 0.2808 | 1.9155 | 0.5239 | 85.3% |
| I11 | 0 | — | — | — | not comparable |
| I12 | 13 | — | — | — | not comparable |

These RMS values describe disagreement with valid broadcast trajectories, not absolute accuracy. The cohorts isolate an input-recency scenario; they do not prove universal improvement, calibrated uncertainty or future release validity. Preserve multiple dated snapshots for genuinely prospective validation. Benchmark OMMs are research artifacts and do not replace the daily accepted-model product.
