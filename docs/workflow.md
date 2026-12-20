# Operator workflow

[Back to showcase](../README.md)

This is a short public guide to the implemented product rather than the installation package.

1. **Configure the organization.** An owner sets issuer details, workspace identity, privacy defaults and staff roles. The branding panel provides a live sign-in preview.
2. **Design a certificate.** Duplicate a built-in template or build a new scene. Add static and dynamic text, images, lines and a verification QR. Inspect a proof, then publish a version.
3. **Import recipients.** Load CSV/XLSX, map fields, choose a matching key and validate the rows. Correct invalid input or explicitly skip invalid rows.
4. **Create a campaign.** Choose a published design version, issue date and optional validity end date.
5. **Run preflight.** Review the selected recipient count, validation results and sample proof before confirming generation.
6. **Process the batch.** Monitor background work. Retry failed items after fixing the cause, or preserve completed records when cancelling pending items.
7. **Export or deliver.** Retrieve individual PDFs, render optional PNG/JPEG copies, request a ZIP or merged PDF, or queue email via a configured SMTP provider.
8. **Manage the lifecycle.** Scan a certificate QR to check its issuer record. Review expiration, revoke when authorized, or correct and reissue without replacing historical PDFs.

![Example certificate issuance preflight](../assets/preflight.webp)

## Scope

The release candidate targets a single organization per installation. It supports A4, US Letter and custom physical page dimensions, and a tested Latin-script font scope. Advanced text shaping, complex scripts and multi-tenant SaaS isolation are not claimed.

Sample records and screenshots use fictional data. No live demo or customer account is provided from this repository.
