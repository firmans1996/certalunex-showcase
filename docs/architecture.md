# Architecture

[Back to showcase](../README.md)

Certalunex is designed for one organization per installation. The authenticated application runs on Laravel with a Vue/Inertia workspace; the public verification page is rendered separately on the server. It does not require a third-party certificate issuance API.

## System overview

```mermaid
flowchart TD
    Staff["Owner / Manager / Viewer"] --> UI["Vue / TypeScript workspace"]
    UI --> App["Laravel web application"]
    App --> Data["MySQL records"]
    App --> Proof["Server-side PDF proof"]
    App --> Queue["Database-backed queue"]
    Queue --> Worker["Issuance / Export / Delivery workers"]
    Worker --> Store["Private document storage"]
    Worker --> Data
    Worker --> SMTP["Optional SMTP provider"]
    Guest["QR verification visitor"] --> Verify["Public verification view"]
    Verify --> Data
```

The diagram describes logical components, not deployment on a specific hosting provider.

## Core design decisions

| Area | Approach |
| :--- | :--- |
| Layout accuracy | Scene geometry in millimeters; rendering and text measurement share font metrics. The browser presents a server-generated proof with interactive editing controls. |
| Certificate consistency | Published template versions, campaign dates and issued document snapshots preserve the historical output. |
| Bulk jobs | Confirmation validates the selected data again. Database constraints and job state prevent duplicate issuance. Generation, archive export and delivery have separate job paths. |
| Recovery | Queued jobs can be retried after transient failures. Cancellation preserves completed records. Corrections supersede the original only after successful replacement generation. |
| Privacy | Staff routes require authentication and permission checks. Public verification exposes limited status fields, and name masking is enabled by default. Individual PDFs are not publicly downloadable. |
| Identity | Workspace branding and issuer identity are separate from the template artwork printed on a certificate. Settings apply at organization level; display preferences are per user. |

## Roles

- **Owner:** organization settings, branding, staff, audit history and operational workflows.
- **Manager:** templates, recipients, campaigns, batch issuance, delivery and certificate lifecycle.
- **Viewer:** authorized operational records, proof and individual issued PDFs; no batch issuance or privileged configuration.

These roles operate within a shared organization, not an isolation boundary for unrelated tenants. Viewers must be trusted to access the organization's data.

## Document lifecycle

```mermaid
flowchart LR
    T["Draft template"] --> P["Published version"]
    P --> C["Campaign"]
    R["Validated recipients"] --> F["Preflight"]
    C --> F
    F --> Q["Confirmed batch"]
    Q --> I["Issued PDF"]
    I --> V["Public QR verification"]
    I --> E["Private export / delivery"]
    I --> X["Expiry / revocation / correction"]
```

The original issued PDF is retained. A correction generates a successor document, while revocation changes verification status rather than rewriting the original.

## Deployment boundary

The application targets PHP 8.3+, MySQL 8, private writable storage, HTTPS and a scheduled worker profile. Compiled frontend assets are included in the private distribution candidate. Specific production hosts, customer environments and external SMTP still require qualification. This repository intentionally omits application code and setup credentials.
