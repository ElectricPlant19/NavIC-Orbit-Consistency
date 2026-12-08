# Current-day NavIC acquisition and recency experiment

Run `20261208T233133249582Z-142f550710` · generated 2026-12-08T23:31:33.249582+00:00

Selected source: https://igs.bkg.bund.de/root_ftp/IGS/BRDC/2026/342/BRDC00WRD_S_20263420000_01D_MN.rnx.gz
SHA-256: `142f5507102de82d35562f7f672a82aabf549024020d2cc41bcee13aa63e6afc`. First received: 2026-12-08T23:31:25.791267+00:00.
Server Last-Modified: Tue, 08 Dec 2026 23:25:30 GMT. HTTP status: 200.
3 of 5 present satellites usable at the acquisition check time.

| PRN | Selected toe UTC | Age minutes | Health | URA m | Assessment |
|---|---|---|---|---|---|
| I02 | 2026-12-08T18:05:18.000Z | 326.1 | 0 | 2.0 | broadcast_gap |
| I09 | 2026-12-08T21:59:42.000Z | 91.7 | 0 | 2.0 | Usable under analysis policy |
| I10 | 2026-12-08T21:59:42.000Z | 91.7 | 0 | 2.0 | Usable under analysis policy |
| I11 | 2026-12-08T14:20:30.000Z | 550.9 | 0 | 8192.0 | broadcast_gap, broadcast_ura_unavailable |
| I12 | 2026-12-08T23:05:18.000Z | 26.1 | 0 | 2.8 | Usable under analysis policy |

## Validity and freshness

The filename and HTTP modification time do not establish ephemeris freshness. Records are checked individually for health, URA, issue consistency and absolute toe age. Limit: ±7200 seconds. Basis: Conservative analysis cutoff based on ISRO SPS ICD v1.1 section 6.2.1.3 nominal 2-hour update cadence; this is NOT an ICD fit-interval guarantee.. This remains a conservative **analysis policy**, not a verified ICD fit-interval guarantee. Unusable records are gaps, never extrapolated. Directory bodies, changed raw files and retrieval events are archived with hashes. A 304 response reuses only a checksum-verified archived body. Acquisition reports are also retained immutably under data/acquisitions.

## Controlled retrospective test

Broadcast agreement only. Current file receipt occurred after the retrospective forecast origin; this is not a verified live forecast or an absolute accuracy assessment.

Forecast origin: 2026-12-08T22:30:00.000Z. Common evaluation ends: 2026-12-08T23:30:00.000Z.
The fresh and delayed cohorts use the same 6-hour training length, optimizer and sampling; the delayed cohort's inputs stop 6 hours earlier. Each model is fitted at its own issue epoch and compared over identical later physical epochs. Training excludes records with toc after its cutoff. This controls numerical time leakage, but toc is not a transmission timestamp: the current file was obtained after the retrospective origin, so actual past availability is **unproven**. This is not a live forecast. Standard GP is frozen at the origin and included only when its snapshot receipt and element epoch both precede the origin.

| PRN | Reference epochs | Fresh model holdout RMS km | Delayed model holdout RMS km | Eligible standard GP RMS km | Reduction vs delayed |
|---|---|---|---|---|---|
| I02 | 0 | — | — | — | not comparable |
| I09 | 13 | 0.1210 | 4.7599 | 1.3586 | 97.5% |
| I10 | 13 | 0.5823 | 2.0697 | 1.5029 | 71.9% |
| I11 | 0 | — | — | — | not comparable |
| I12 | 13 | — | — | — | not comparable |

These RMS values describe disagreement with valid broadcast trajectories, not absolute accuracy. The cohorts isolate an input-recency scenario; they do not prove universal improvement, calibrated uncertainty or future release validity. Preserve multiple dated snapshots for genuinely prospective validation. Benchmark OMMs are research artifacts and do not replace the daily accepted-model product.
