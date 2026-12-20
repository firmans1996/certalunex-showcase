# Validation and local benchmark

[Back to showcase](../README.md)

**Recorded run:** 20 December 2026, version 1.1.0-rc.1. This page summarizes the private QA evidence without publishing source code, test accounts, internal logs or synthetic recipient spreadsheets.

## Environment and scope

The controlled environment used Linux, PHP 8.4.28, MySQL 8.0.46, the database queue, local file storage and Chromium. The PHPUnit suite was also run under PHP 8.3.6. A fresh browser installation, CLI installation, migration from the previous private release and local TLS deployment were exercised.

| Check | Observed result |
| :--- | :--- |
| Automated feature suite | 10 tests / 160 assertions passed on each tested PHP runtime |
| Print regression | A4 / US Letter portrait and landscape plus a custom size; PDF metrics, text, sample QR and six built-in template fixtures checked |
| Rendering parity | Recorded 72 and 216 DPI comparisons matched text positions and raster outside the expected live-QR area |
| Import / data integrity | CSV and XLSX validation, duplicate updates, rejected content, worksheet/header mapping and padded IDs exercised |
| Access and branding | Role boundaries, demo restrictions, branding fields, logo/favicon updates, privacy and personal preferences exercised |
| Recovery | Coordinated restore and abandoned queue reservation recovery exercised |
| Responsive review | 16 views and four settings panels at five viewport widths; no recorded document overflow or unexpected browser errors |
| Dependency audit | Composer and npm reported zero known vulnerability advisories at the time of the run; not a continuing security guarantee |

## Issuance and export benchmark

The benchmark used one included geometric design with Latin text, accents and a QR on each page. One batch was measured for each size. Setup includes selection, preflight and confirmation; rendering covers draining issuance jobs. Both exports are separate operations.

| Records | Setup (s) | Render (s) | ZIP (s) | PDF merge (s) | Peak PHP memory (MiB) | Failed |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 10 | 0.083 | 0.406 | 0.057 | 0.142 | 34 | 0 |
| 100 | 0.134 | 2.958 | 0.357 | 1.060 | 34 | 0 |
| 1,000 | 1.054 | 27.661 | 3.483 | 9.596 | 42 | 0 |

At 1,000 records, the resulting ZIP was approximately 138 MB and the merged document approximately 2.53 MB. Checks covered archive CRCs, safe and distinct PDF filenames, PDF headers, merged page counts and text/QR contents for the first, middle and final records.

These measurements are **not performance guarantees**. Larger artwork, longer text, different hardware, storage performance and concurrent operations can change timing and resource consumption. The application limits active recipient selection to 2,000 per batch; the benchmark qualifies only through 1,000.

## Remaining release work

- Qualify an actual hosting provider, external scheduler, public HTTPS origin and live SMTP service.
- Test physical prints and scanning on real devices; extend browser and language coverage.
- Complete independent review of security, commercial distribution eligibility, third-party rights and brand clearance.

No independent penetration test, production SLA, marketplace approval or verification on an actual customer hosting account is claimed.
