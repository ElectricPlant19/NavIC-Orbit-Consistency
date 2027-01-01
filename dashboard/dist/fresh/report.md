# Current-day NavIC acquisition and recency experiment

Run `20270101T003055220731Z-0478f0d4db` · generated 2027-01-01T00:30:55.220731+00:00

Selected source: https://igs.bkg.bund.de/root_ftp/IGS/BRDC/2027/001/BRDC00WRD_S_20270010000_01D_MN.rnx.gz
SHA-256: `0478f0d4db5fc1a56894b1596a0f7e55a6adafaa2b5c7d873f82f2a9ea075ba1`. First received: 2027-01-01T00:30:47.265339+00:00.
Server Last-Modified: Fri, 01 Jan 2027 00:25:02 GMT. HTTP status: 200.
2 of 2 present satellites usable at the acquisition check time.

| PRN | Selected toe UTC | Age minutes | Health | URA m | Assessment |
|---|---|---|---|---|---|
| I02 | 2027-01-01T00:05:18.000Z | 25.5 | 0 | 2.0 | Usable under analysis policy |
| I10 | 2026-12-31T23:59:42.000Z | 31.1 | 0 | 2.0 | Usable under analysis policy |

## Validity and freshness

The filename and HTTP modification time do not establish ephemeris freshness. Records are checked individually for health, URA, issue consistency and absolute toe age. Limit: ±7200 seconds. Basis: Conservative analysis cutoff based on ISRO SPS ICD v1.1 section 6.2.1.3 nominal 2-hour update cadence; this is NOT an ICD fit-interval guarantee.. This remains a conservative **analysis policy**, not a verified ICD fit-interval guarantee. Unusable records are gaps, never extrapolated. Directory bodies, changed raw files and retrieval events are archived with hashes. A 304 response reuses only a checksum-verified archived body. Acquisition reports are also retained immutably under data/acquisitions.

## Controlled retrospective test

Broadcast agreement only. Current file receipt occurred after the retrospective forecast origin; this is not a verified live forecast or an absolute accuracy assessment.

Forecast origin: 2026-12-31T23:30:00.000Z. Common evaluation ends: 2027-01-01T00:30:00.000Z.
The fresh and delayed cohorts use the same 6-hour training length, optimizer and sampling; the delayed cohort's inputs stop 6 hours earlier. Each model is fitted at its own issue epoch and compared over identical later physical epochs. Training excludes records with toc after its cutoff. This controls numerical time leakage, but toc is not a transmission timestamp: the current file was obtained after the retrospective origin, so actual past availability is **unproven**. This is not a live forecast. Standard GP is frozen at the origin and included only when its snapshot receipt and element epoch both precede the origin.

| PRN | Reference epochs | Fresh model holdout RMS km | Delayed model holdout RMS km | Eligible standard GP RMS km | Reduction vs delayed |
|---|---|---|---|---|---|
| I02 | 13 | — | 3.2206 | — | not comparable |
| I10 | 13 | — | 4.5938 | 1.1215 | not comparable |

These RMS values describe disagreement with valid broadcast trajectories, not absolute accuracy. The cohorts isolate an input-recency scenario; they do not prove universal improvement, calibrated uncertainty or future release validity. Preserve multiple dated snapshots for genuinely prospective validation. Benchmark OMMs are research artifacts and do not replace the daily accepted-model product.
