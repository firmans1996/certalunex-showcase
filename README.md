# Certalunex

**Self-hosted certificate design, bulk issuance and verification**

A full-stack certificate management application for organizations that need to issue consistent, personalized documents at scale. Certalunex brings the certificate editor, spreadsheet import, issuance queue, document exports and public verification into one workspace.

**Version:** 1.1 release candidate · **Status:** Development showcase, tested locally

![Certalunex organization dashboard with certificate statistics, issuance history and system health](assets/dashboard.webp)

*All screenshots in this repository show the actual application running with fictional organization and recipient data. They do not represent customer deployments.*

## What the application does

| Workflow | Capability |
| :--- | :--- |
| Design | Visual editor, reusable templates, millimeter-based positioning, dynamic fields, QR codes and PDF proofs |
| Prepare | CSV/XLSX import, field mapping, validation and duplicate handling |
| Issue | Campaigns, preflight previews, background processing, cancellation, retry and immutable issued documents |
| Deliver | Individual PDF, PNG/JPEG, batch ZIP, merged print PDF and optional SMTP delivery |
| Verify | QR-based public verification, privacy masking, expiry, revocation and correction |
| Administer | Owner, manager and viewer roles; organization and workspace branding; mail settings; audit history and per-user preferences |

## Product tour

### Template studio

Build a reusable certificate on a physical page grid. Place and resize elements, insert variable fields, choose fonts and inspect a server-rendered proof before publishing a template version.

![Template designer with certificate canvas, toolbar, layers and positioning controls](assets/editor.webp)

### Import and issue

Map a spreadsheet to recipient and custom fields. Validate the data before importing and review a representative certificate before starting issuance.

| Spreadsheet import | Issuance preflight |
| :--- | :--- |
| ![Recipient import and column mapping](assets/import.webp) | ![Issuance preflight with certificate proof](assets/preflight.webp) |

### Batch processing

Track a background batch and obtain a ZIP archive, manifest or merged print PDF when processing completes. Completed documents remain available despite other failed or cancelled items.

![Completed issuance batch and separate document exports](assets/batch.webp)

### Branding and public verification

An owner can configure the workspace name, logo, favicon, color theme, sign-in content and public verification presentation separately from the printable template.

| White-label branding | Public verification |
| :--- | :--- |
| ![Organization branding with a live sign-in preview](assets/branding.webp) | ![Verification record with a masked recipient name](assets/branded-verification.webp) |

## Technology

| Layer | Technology |
| :--- | :--- |
| Application | PHP, Laravel 13 |
| Frontend | Vue 3, TypeScript, Inertia, Tailwind CSS, Vite |
| Certificate editor | Fabric.js, PDF.js |
| Persistence and background work | MySQL 8, Laravel database queues and scheduler |
| Documents and import | FPDF, embedded DejaVu font subsets, BaconQrCode, PhpSpreadsheet |
| Testing | PHPUnit, browser automation, PDF and archive regression checks |

## Engineering highlights

- A versioned scene uses real page coordinates; proofs and issued PDFs share the server layout engine.
- Campaigns pin a published template version. Issued documents keep a snapshot of their input values.
- Database transactions and unique constraints guard duplicate generation; jobs can be recovered and retried.
- Files are stored privately, and public QR links return a restricted verification record rather than a downloadable document.
- Owners manage organization-wide branding while staff preferences remain per account.

See [Architecture](docs/architecture.md) and [Operator workflow](docs/workflow.md) for a closer look.

## Validation snapshot

The V1.1 release candidate was exercised in a controlled local environment on 20 December 2026.

| Validation | Recorded result |
| :--- | :--- |
| PHPUnit on PHP 8.3.6 and PHP 8.4.28 | 10 tests, 160 assertions passed on each runtime |
| Batch issuance | 10, 100 and 1,000 records completed with no failed items in the measured runs |
| PDF and export integrity | Archive CRCs, safe and unique filenames, merged page counts, selected text and QR contents passed |
| Responsive views | 16 views at five viewport widths, 360–1,440 px, with no recorded document overflow |
| Branding and access | Owner-only configuration, personal preferences, public identity and masked verification exercised |

The 1,000-record local run took **27.661 seconds to drain the rendering jobs**, using one included geometric template and synthetic Latin-script data. ZIP creation and PDF merging were separate operations. These are measured development results, not production performance guarantees.

[Read the validation notes and benchmark context](docs/validation.md).

## Project status

This is a public portfolio showcase, not an open-source application or a downloadable product. The commercial application source, release archive, test credentials and private logs are not included. A live demo and commercial release have not been published; real-host qualification and final distribution review remain pending.

The project follows a user-defined development specification and includes substantial AI-assisted implementation, design, testing and documentation. The public materials describe the actual implemented application and recorded local tests, without claiming independent human authorship or third-party certification.

For the public repository, screenshots and descriptive documentation are provided for project evaluation only. No license to distribute the application is granted here. Third-party components are acknowledged in the technology overview.
