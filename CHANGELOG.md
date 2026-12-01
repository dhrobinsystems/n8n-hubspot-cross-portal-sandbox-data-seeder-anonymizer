# Changelog

All notable changes to `n8n-hubspot-cross-portal-sandbox-data-seeder-anonymizer` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-01

### Added
- Initial production-ready release of `n8n-hubspot-cross-portal-sandbox-data-seeder-anonymizer`.
- **Target Sandbox Portal Guard:** Pre-flight verification against `/account-info/v3/details` enforcing `SANDBOX` / `DEVELOPER` / `APP_DEVELOPER` account types and optional `TARGET_SANDBOX_PORTAL_ID` allowlisting before any write operation.
- **Stratified Graph Extraction:** Bounded Company sampling (`<= 100`) paired with HubSpot CRM v4 batch association lookups (`companies -> contacts` and `companies -> deals`) and CRM v3 batch object reads.
- **Deterministic HMAC-SHA256 PII Anonymizer:** Synthesizes repeatable `@example.test` emails, `sbx-<hash>.example.test` company domains, `zzz_SBX_` prefixed company/deal names, NANP `555-01xx` phone numbers, and optional `±15%` financial amount jitter.
- **PII Leak Guard:** Post-sanitization regex assertion that hard-aborts execution if any email address outside the configured synthetic domain survives.
- **Dry-Run Mode & Audit Reporting:** Safe default `DRY_RUN=true` execution path with full preview payload output and optional Slack summary notification.