# Current-day NavIC acquisition and recency experiment

Run `20261204T144743587642Z-219fa5933e` · generated 2026-12-04T14:47:43.587642+00:00

Selected source: https://igs.bkg.bund.de/root_ftp/IGS/BRDC/2026/338/BRDC00WRD_S_20263380000_01D_MN.rnx.gz
SHA-256: `219fa5933e39f9065f8695b32ff68afaa32304859eb05504bf7d7442bf39a57c`. First received: 2026-12-04T14:47:41.697870+00:00.
Server Last-Modified: Fri, 04 Dec 2026 14:40:33 GMT. HTTP status: 200.
3 of 5 present satellites usable at the acquisition check time.

| PRN | Selected toe UTC | Age minutes | Health | URA m | Assessment |
|---|---|---|---|---|---|
| I02 | 2026-12-04T14:20:30.000Z | 27.2 | 0 | 2.0 | Usable under analysis policy |
| I09 | 2026-12-04T13:59:42.000Z | 48.0 | 0 | 2.0 | Usable under analysis policy |
| I10 | 2026-12-04T13:59:42.000Z | 48.0 | 0 | 2.0 | Usable under analysis policy |
| I11 | 2026-12-04T11:20:30.000Z | 207.2 | 0 | 8192.0 | broadcast_gap, broadcast_ura_unavailable |
| I12 | 2026-12-04T00:50:06.000Z | 837.6 | 0 | 2.8 | broadcast_gap |

## Validity and freshness

The filename and HTTP modification time do not establish ephemeris freshness. Records are checked individually for health, URA, issue consistency and absolute toe age. Limit: ±7200 seconds. Basis: Conservative analysis cutoff based on ISRO SPS ICD v1.1 section 6.2.1.3 nominal 2-hour update cadence; this is NOT an ICD fit-interval guarantee.. This remains a conservative **analysis policy**, not a verified ICD fit-interval guarantee. Unusable records are gaps, never extrapolated. Directory bodies, changed raw files and retrieval events are archived with hashes. A 304 response reuses only a checksum-verified archived body. Acquisition reports are also retained immutably under data/acquisitions.

## Controlled retrospective test

Broadcast agreement only. Current file receipt occurred after the retrospective forecast origin; this is not a verified live forecast or an absolute accuracy assessment.

Forecast origin: 2026-12-04T13:45:00.000Z. Common evaluation ends: 2026-12-04T14:45:00.000Z.
The fresh and delayed cohorts use the same 6-hour training length, optimizer and sampling; the delayed cohort's inputs stop 6 hours earlier. Each model is fitted at its own issue epoch and compared over identical later physical epochs. Training excludes records with toc after its cutoff. This controls numerical time leakage, but toc is not a transmission timestamp: the current file was obtained after the retrospective origin, so actual past availability is **unproven**. This is not a live forecast. Standard GP is frozen at the origin and included only when its snapshot receipt and element epoch both precede the origin.

| PRN | Reference epochs | Fresh model holdout RMS km | Delayed model holdout RMS km | Eligible standard GP RMS km | Reduction vs delayed |
|---|---|---|---|---|---|
| I02 | 13 | 0.6345 | 5.5769 | 4.9494 | 88.6% |
| I09 | 13 | 0.2795 | 1.0934 | 1.8124 | 74.4% |
| I10 | 13 | 0.2000 | 5.2165 | 1.0935 | 96.2% |
| I11 | 0 | — | — | — | not comparable |
| I12 | 0 | — | — | — | not comparable |

These RMS values describe disagreement with valid broadcast trajectories, not absolute accuracy. The cohorts isolate an input-recency scenario; they do not prove universal improvement, calibrated uncertainty or future release validity. Preserve multiple dated snapshots for genuinely prospective validation. Benchmark OMMs are research artifacts and do not replace the daily accepted-model product.
