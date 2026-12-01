# n8n-hubspot-cross-portal-sandbox-data-seeder-anonymizer

Clones a stratified, relationally intact subset of production HubSpot Companies, Contacts, Deals, and v4 Associations into a Developer or Enterprise Sandbox while deterministically hashing and masking all PII (`@example.test`) for safe QA testing.

```text
+-------------------+     +-----------------------+     +---------------------------+
|  Manual / Webhook | --> | Normalize Run Config  | --> | Verify Target Portal Info |
+-------------------+     +-----------------------+     +---------------------------+
                                                                      |
                                                                      v
+-------------------+     +-----------------------+     +---------------------------+
| Batch Read Source | <-- | Select Bounded Subset | <-- | Fetch Source Companies &  |
| Contacts & Deals  |     | IDs (<= 100/batch)    |     | v4 Associations (Read)    |
+-------------------+     +-----------------------+     +---------------------------+
          |
          v
+-----------------------------------+     +-----------------------------------------+
| Deterministic PII Anonymizer &    | --> | Dry-Run Gate (DRY_RUN = true default)   |
| Regex Leak Guard (@example.test)  |     +-----------------------------------------+
+-----------------------------------+               |                       |
                                             [DRY_RUN=true]          [DRY_RUN=false]
                                                    |                       |
                                                    v                       v
                                          +-------------------+   +-------------------+
                                          | Dry-Run Preview   |   | Upsert Companies, |
                                          | Report (No Write) |   | Contacts, Deals & |
                                          +-------------------+   | v4 Associations   |
                                                    |             +-------------------+
                                                    |                       |
                                                    +-----------+-----------+
                                                                |
                                                                v
                                                    +-----------------------+
                                                    | Optional Slack Alert  |
                                                    | & Final JSON Report   |
                                                    +-----------------------+
```

---

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [⚠️ Disclaimer & Liability Limitation](#️-disclaimer--liability-limitation)
- [License](#license)

---

## Why This Design

Testing HubSpot workflows, custom code actions, lead routing rules, or revenue attribution pipelines in a Developer or Enterprise Sandbox fails when the sandbox is empty or filled with flat, disconnected CSV imports. Conversely, copying raw production records directly into a sandbox violates GDPR/CCPA data minimization principles, risks triggering outbound email sequences to real customers, and exposes sensitive customer data to contractors or external QA environments.

| Engineering Challenge | Architectural Solution in This Workflow |
| :--- | :--- |
| **Accidental Write to Production** | Dual credential isolation (`YOUR_SOURCE_PRODUCTION_HUBSPOT_CREDENTIAL` vs. `YOUR_TARGET_SANDBOX_HUBSPOT_CREDENTIAL`) paired with a pre-flight `GET /account-info/v3/details` check that hard-aborts unless `accountType` is `SANDBOX`, `DEVELOPER`, or `APP_DEVELOPER` and matches `TARGET_SANDBOX_PORTAL_ID`. |
| **PII Leakage & Accidental Outbound Emails** | All personal names, email addresses, company names, domains, and phone numbers are replaced via HMAC-SHA256 deterministic synthesis (`@example.test` reserved RFC 6761 domain, `555-01xx` NANP reserved fictional numbers). A post-sanitization regex scan hard-aborts execution if any non-synthetic email token survives. |
| **Loss of Relational Graph Integrity** | Rather than sampling Companies, Contacts, and Deals independently (which creates orphan records), the workflow samples anchor Companies first, traverses `crm/v4/associations` to capture their connected Contacts and Deals, and reconstructs those exact v4 associations in the target sandbox. |
| **Idempotency Across Repeated QA Runs** | Deterministic HMAC-SHA256 digests keyed by `SANDBOX_HASH_SALT`, object type, and source ID produce identical synthetic domains (`sbx-<hash>.example.test`) and synthetic emails (`<first>.<last>.<hash>@example.test`) across runs, enabling clean `batch/upsert` operations without duplicate sprawl. |
| **HubSpot API Rate Limits & Batch Caps** | Uses HubSpot CRM v3 batch endpoints (`batch/read`, `batch/upsert`, `batch/create`) and CRM v4 association batch endpoints (`associations/.../batch/read`, `associations/.../batch/create`) bounded to `<= 100` objects per call with retry backoff. |
| **Pipeline & Stage Drift Between Portals** | Includes a configurable `DEAL_STAGE_MAP_JSON` dictionary so production deal stage internal IDs map cleanly to target sandbox pipeline stage IDs without triggering `400 Bad Request` validation errors. |

---

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

### Mermaid Architecture Flow

```mermaid
flowchart TD
    T1["Manual Trigger"] --> CFG["Normalize Run Config"]
    T2["Webhook Trigger POST"] --> CFG
    CFG --> VTP["Verify Target Sandbox Portal"]
    VTP --> GUARD["Enforce Target Sandbox Guard"]
    GUARD --> FSC["Fetch Source Companies Read-Only"]
    FSC --> PAL["Prepare Association Lookup Inputs"]
    PAL --> RCCA["Read Source Company-Contact Associations"]
    PAL --> RCDA["Read Source Company-Deal Associations"]
    RCCA --> MAM["Merge Association Maps"]
    RCDA --> MAM
    MAM --> SBS["Select Bounded Subset IDs"]
    SBS --> BRC["Batch Read Source Contacts"]
    SBS --> BRD["Batch Read Source Deals"]
    BRC --> MOD["Merge Contact and Deal Payloads"]
    BRD --> MOD
    MOD --> ANON["Deterministic PII Anonymizer and Leak Guard"]
    ANON --> DRG{"Dry-Run Gate Live Write?"}
    DRG -- "false (Dry-Run)" --> DRR["Build Dry-Run Preview Report"]
    DRG -- "true (Live Seed)" --> USC["Upsert Sandbox Companies"]
    USC --> USCT["Upsert Sandbox Contacts"]
    USCT --> CSD["Create Sandbox Deals"]
    CSD --> MAP["Map Source-to-Sandbox IDs"]
    MAP --> WCCA["Write Sandbox Company-Contact Associations"]
    MAP --> WCDA["Write Sandbox Company-Deal Associations"]
    WCCA --> MAW["Merge Association Write Results"]
    WCDA --> MAW
    MAW --> BLR["Build Live Seeding Report"]
    DRR --> SLK{"Slack Notification Enabled?"}
    BLR --> SLK
    SLK -- "true" --> PSLK["Post Run Summary to Slack"]
    SLK -- "false" --> OUT["Final Execution Output"]
    PSLK --> OUT
```

### Stage-by-Stage Execution Breakdown

1. **Stage 1: Trigger & Configuration Normalization (`Manual Trigger`, `Webhook Trigger`, `Normalize Run Config`)**
   - Accepts ad-hoc runs via n8n UI or CI/CD triggers via `POST /webhook/hubspot-sandbox-seeder`.
   - Parses and clamps `company_limit` (`1..100`), `max_contacts_per_company` (`1..10`), and `max_deals_per_company` (`1..10`).
   - Enforces that `SANDBOX_HASH_SALT` has been changed from its default placeholder before permitting `DRY_RUN=false`.
2. **Stage 2: Target Portal Safety Guard (`Verify Target Sandbox Portal`, `Enforce Target Sandbox Guard`)**
   - Calls `GET https://api.hubapi.com/account-info/v3/details` using **only** the Target Sandbox credential.
   - Verifies that `accountType` belongs to `["SANDBOX", "DEVELOPER", "APP_DEVELOPER"]` (when `REQUIRE_SANDBOX_ACCOUNT_TYPE=true`) and that `portalId` matches `TARGET_SANDBOX_PORTAL_ID` (when configured).
   - Terminates execution immediately if a production credential was accidentally bound to the target slot.
3. **Stage 3: Stratified Graph Extraction (`Fetch Source Companies`, `Read Source Company-Contact/Deal Associations`, `Batch Read Source Contacts/Deals`)**
   - Queries Source Production Companies sorted by `hs_lastmodifieddate DESC` via `POST /crm/v3/objects/companies/search` (read-only).
   - Resolves connected Contact IDs and Deal IDs in parallel via `POST /crm/v4/associations/companies/{objectType}/batch/read`.
   - Applies per-company caps (`MAX_CONTACTS_PER_COMPANY`, `MAX_DEALS_PER_COMPANY`) and a global cap of `100` objects per type so every subsequent batch call fits inside a single HubSpot batch payload.
4. **Stage 4: Deterministic Pseudonymization & Leak Guard (`Deterministic PII Anonymizer & Leak Guard`)**
   - Computes `HMAC-SHA256(SANDBOX_HASH_SALT, "{objectType}:{sourceId}")` using Node's native `crypto` module.
   - Replaces Company `name` with `zzz_SBX_Account_<HASH>` and `domain` with `sbx-<hash>.example.test`.
   - Generates deterministic synthetic personas (`Avery Mercer [SBX]`) and `@example.test` addresses.
   - Replaces phone numbers with reserved fictional NANP numbers (`+1-555-01xx-xxxx`) and applies deterministic `±15%` financial jitter to `annualrevenue` and `amount` (when `JITTER_FINANCIAL_AMOUNTS=true`).
   - Runs a strict regex scan across the entire serialized output payload; if any email address outside `@example.test` (or `SYNTHETIC_EMAIL_DOMAIN`) is detected, the node throws a fatal error before reaching the write gate.
5. **Stage 5: Dry-Run Gate & Sandbox Seeding (`Dry-Run Gate`, `Upsert Sandbox Companies`, `Upsert Sandbox Contacts`, `Create Sandbox Deals`, `Map Source-to-Sandbox IDs`, `Write Sandbox Associations`)**
   - When `DRY_RUN=true`, bypasses all write HTTP nodes and returns a full sanitization preview report.
   - When `DRY_RUN=false`, upserts Companies (`idProperty: "domain"`), upserts Contacts (`idProperty: "email"`), creates Deals, maps Source IDs to newly returned Sandbox IDs, and writes v4 associations (`HUBSPOT_DEFINED` type `280` for Company-to-Contact and type `342` for Company-to-Deal).
6. **Stage 6: Audit Reporting (`Build Live Seeding Report`, `Post Run Summary to Slack`, `Final Execution Output`)**
   - Emits a structured JSON audit summary containing run metadata, target portal verification details, PII leak scan counts, and object/association write counts, optionally posting a formatted summary to Slack.

---

## Prerequisites & Required Scopes / Credentials

### Software & Runtime Requirements
- **n8n Version:** `v1.65.0` or higher (supports `httpRequest` v4.2, `merge` v3, and Code node `crypto` module).
- **HubSpot Source Portal:** Standard, Professional, or Enterprise HubSpot portal containing source CRM data.
- **HubSpot Target Portal:** HubSpot Developer Test Account or Enterprise Sandbox portal.

### Private App Scopes

Create **two separate Private Apps**—one in the Source portal (strictly read-only) and one in the Target Sandbox portal:

| Portal Role | Credential Placeholder in Workflow | Required HubSpot Private App Scopes | Explicitly Excluded Scopes |
| :--- | :--- | :--- | :--- |
| **Source (Production)** | `YOUR_SOURCE_PRODUCTION_HUBSPOT_CREDENTIAL` | `crm.objects.companies.read`<br>`crm.objects.contacts.read`<br>`crm.objects.deals.read` | **Do NOT grant any `.write` scopes** to the Source Private App token. |
| **Target (Sandbox)** | `YOUR_TARGET_SANDBOX_HUBSPOT_CREDENTIAL` | `crm.objects.companies.read`<br>`crm.objects.companies.write`<br>`crm.objects.contacts.read`<br>`crm.objects.contacts.write`<br>`crm.objects.deals.read`<br>`crm.objects.deals.write`<br>`account-info.security.read` (or standard portal details access) | Production portal credentials must never be linked here. |
| **Slack (Optional)** | `YOUR_SLACK_CREDENTIAL` | `chat:write` (and `chat:write.public` if posting to public channels without joining) | Not required if `SLACK_NOTIFY_ENABLED=false`. |

### Pre-Run Checklist
- [ ] Confirm Target HubSpot account is a **Sandbox** or **Developer Test Account**.
- [ ] Generate a unique 32+ character random string for `SANDBOX_HASH_SALT`.
- [ ] Verify that Source Private App has **zero write scopes**.
- [ ] Verify custom deal stage internal names in `DEAL_STAGE_MAP_JSON` match valid stages in the Target Sandbox `default` pipeline.

---

## Quick Start & Staged Go-Live Steps

### Step 1: Import & Bind Credentials
1. Copy `workflow.json` and import it into your n8n instance via **Workflows -> Import from File / Clipboard**.
2. Open **Verify Target Sandbox Portal**, **Upsert Sandbox Companies**, **Upsert Sandbox Contacts**, **Create Sandbox Deals**, and both **Write Sandbox ... Associations** nodes, and bind them to `YOUR_TARGET_SANDBOX_HUBSPOT_CREDENTIAL`.
3. Open **Fetch Source Companies (Read-Only)**, **Read Source Company-Contact Associations**, **Read Source Company-Deal Associations**, **Batch Read Source Contacts**, and **Batch Read Source Deals**, and bind them to `YOUR_SOURCE_PRODUCTION_HUBSPOT_CREDENTIAL`.

### Step 2: Configure Environment Variables
Copy `.env.example` into your n8n environment configuration (or Docker Compose / Kubernetes secret store) and set:
- `DRY_RUN=true`
- `SANDBOX_HASH_SALT=<your-random-32-char-secret>`
- `TARGET_SANDBOX_PORTAL_ID=<your-sandbox-portal-id>`
- `REQUIRE_SANDBOX_ACCOUNT_TYPE=true`

### Step 3: Execute Stage 1 Verification (Dry-Run Mode)
Trigger the workflow manually or via webhook while `DRY_RUN=true`:

```bash
curl -X POST "https://your-n8n-instance.example/webhook/hubspot-sandbox-seeder" \
  -H "Content-Type: application/json" \
  -d '{
    "dry_run": true,
    "company_limit": 5,
    "max_contacts_per_company": 2,
    "max_deals_per_company": 1
  }'
```

Inspect `Final Execution Output` to confirm:
- `targetPortal.accountType` is `SANDBOX` or `DEVELOPER`.
- `piiAudit.leakedEmailTokens` equals `0`.
- `samplePreview` shows synthetic `@example.test` emails and `zzz_SBX_Account_*` names.

### Step 4: Execute Stage 2 Controlled Live Seed (Small Batch)
Run a controlled live seed of 5 Companies into your Sandbox:

```bash
curl -X POST "https://your-n8n-instance.example/webhook/hubspot-sandbox-seeder" \
  -H "Content-Type: application/json" \
  -d '{
    "dry_run": false,
    "company_limit": 5,
    "max_contacts_per_company": 2,
    "max_deals_per_company": 2
  }'
```

Open your Target HubSpot Sandbox UI and verify that the 5 `zzz_SBX_Account_*` Companies appear with associated `[SBX]` Contacts and `zzz_SBX_Opportunity_*` Deals.

### Step 5: Scale to Full QA Subset
Once verified, increase `company_limit` up to `50`–`100` (keeping total Contacts and Deals per run `<= 100`) or schedule periodic refreshes using the same `SANDBOX_HASH_SALT` for idempotent upserts.

---

## Configuration / Environment Variables & Parameters

All parameters can be supplied either via n8n environment variables (`$env.*`) or overridden per execution via the Webhook JSON request body.

| Environment Variable | Webhook JSON Key | Type | Default | Description & Operational Behavior |
| :--- | :--- | :--- | :--- | :--- |
| `DRY_RUN` | `dry_run` | Boolean | `true` | When `true`, runs extraction, anonymization, and PII leak checks but skips all Target Sandbox writes. |
| `SANDBOX_HASH_SALT` | `hash_salt` | String | `CHANGE_ME_DEFAULT_SANDBOX_SALT` | Secret salt for HMAC-SHA256 deterministic hashing. Must be customized before `DRY_RUN=false` is allowed. |
| `TARGET_SANDBOX_PORTAL_ID` | `target_portal_id` | String | `""` | Optional allowlisted HubSpot `portalId` for the Target Sandbox. If set, any mismatch hard-aborts the run. |
| `REQUIRE_SANDBOX_ACCOUNT_TYPE` | `require_sandbox_account_type` | Boolean | `true` | Requires `/account-info/v3/details` `accountType` to be `SANDBOX`, `DEVELOPER`, or `APP_DEVELOPER`. |
| `SEED_COMPANY_LIMIT` | `company_limit` | Integer | `25` | Number of recent Source Companies to sample (`1` to `100`). |
| `MAX_CONTACTS_PER_COMPANY` | `max_contacts_per_company` | Integer | `3` | Maximum associated Contacts cloned per sampled Company (`1` to `10`, capped at `100` total). |
| `MAX_DEALS_PER_COMPANY` | `max_deals_per_company` | Integer | `2` | Maximum associated Deals cloned per sampled Company (`1` to `10`, capped at `100` total). |
| `SYNTHETIC_EMAIL_DOMAIN` | `synthetic_email_domain` | String | `example.test` | Reserved domain suffix used for all synthesized Contact emails and Company domains (`sbx-<hash>.example.test`). |
| `SANDBOX_RECORD_PREFIX` | `record_prefix` | String | `zzz_SBX_` | Prefix prepended to Company and Deal names so QA records sort cleanly to the bottom of list views. |
| `JITTER_FINANCIAL_AMOUNTS` | `jitter_financials` | Boolean | `true` | Applies deterministic `±15%` variance to Company `annualrevenue` and Deal `amount` values. |
| `DEAL_STAGE_MAP_JSON` | `deal_stage_map` | JSON String | Standard HubSpot stage map | JSON object mapping Source `dealstage` internal IDs to Target Sandbox `dealstage` internal IDs. |
| `SLACK_NOTIFY_ENABLED` | `slack_notify` | Boolean | `false` | Enables posting a sanitized run summary to Slack upon completion. |
| `SLACK_CHANNEL_NAME` | `slack_channel` | String | `YOUR_SLACK_CHANNEL_NAME` | Target Slack channel name when `SLACK_NOTIFY_ENABLED=true`. |

---

## Data / Payload / Field / Assertion Reference

### Deterministic PII Transformation Matrix

| Object | Source Property | Transformation Strategy | Example Sanitized Output |
| :--- | :--- | :--- | :--- |
| **Company** | `name` | `SANDBOX_RECORD_PREFIX` + `Account_` + uppercase 10-char HMAC digest | `zzz_SBX_Account_8F3A19C04E` |
| **Company** | `domain` | `sbx-` + lowercase 10-char HMAC digest + `.` + `SYNTHETIC_EMAIL_DOMAIN` | `sbx-8f3a19c04e.example.test` |
| **Company** | `annualrevenue` | Deterministic `±15%` jitter (minimum `100`) when `JITTER_FINANCIAL_AMOUNTS=true` | `142500` |
| **Company** | `phone` | Replaced with NANP reserved fictional range `+1-555-01xx-xxxx` | `+1-555-0142-88` |
| **Company** | `description` | Replaced with static metadata note referencing only the anonymized hash | `Anonymized sandbox clone of source company hash 8f3a19c04e. All PII stripped.` |
| **Contact** | `email` | `<syntheticFirst>.<syntheticLast>.<12-char-hash>@<SYNTHETIC_EMAIL_DOMAIN>` | `avery.mercer.4b91e02c7a11@example.test` |
| **Contact** | `firstname` / `lastname` | Deterministic index into curated neutral name tables + `[SBX]` suffix | `Avery` / `Mercer [SBX]` |
| **Contact** | `phone` / `mobilephone` | Replaced with NANP reserved fictional range `+1-555-01xx-xxxx` | `+1-555-0173-19` |
| **Deal** | `dealname` | `SANDBOX_RECORD_PREFIX` + `Opportunity_` + uppercase 10-char HMAC digest | `zzz_SBX_Opportunity_2D7E91B40A` |
| **Deal** | `amount` | Deterministic `±15%` jitter (minimum `100`) when `JITTER_FINANCIAL_AMOUNTS=true` | `28400` |
| **Deal** | `dealstage` | Mapped through `DEAL_STAGE_MAP_JSON` (falls back to source stage ID) | `qualifiedtobuy` |
| **Deal** | `description` | Replaced with static metadata note referencing only the anonymized hash | `Anonymized sandbox deal clone (hash 2d7e91b40a).` |

### HubSpot CRM v4 Association Type IDs Used

| Association Direction | Category | `associationTypeId` | HubSpot Standard Definition |
| :--- | :--- | :--- | :--- |
| Company -> Contact | `HUBSPOT_DEFINED` | `280` | Primary / standard Company-to-Contact association |
| Company -> Deal | `HUBSPOT_DEFINED` | `342` | Primary / standard Company-to-Deal association |

---

## Error Handling, Rate Limits & Edge Cases

- **HubSpot `429 Too Many Requests` & Transient `5xx` Errors:** Every HTTP Request node is configured with automatic retry (`maxTries: 3`, `waitBetweenTries: 1500ms–2500ms`) and uses batch endpoints (`batch/read`, `batch/upsert`, `batch/create`) to minimize burst consumption against HubSpot's rolling rate-limit window.
- **Empty Source Associations (Companies Without Contacts or Deals):** When a sampled set of Companies has zero associated Contacts or Deals, `Select Bounded Subset IDs` passes a safe dummy lookup `['0']` to `batch/read` with `onError: continueRegularOutput`, and the anonymizer filters against `validContactIdSet` / `validDealIdSet` so empty arrays are handled cleanly without halting the workflow.
- **Deal Upsert vs. Create Behavior:** Because HubSpot Deals do not have a built-in unique natural key property like `email` (Contacts) or `domain` (Companies) unless a custom unique property is configured in the Sandbox, `Create Sandbox Deals` uses `crm/v3/objects/deals/batch/create` out of the box. If you create a custom unique property in your Sandbox, you can switch `Create Sandbox Deals` to `crm/v3/objects/deals/batch/upsert` using that `idProperty`.
- **PII Leak Guard Hard Abort:** Before entering `Dry-Run Gate`, the anonymizer inspects every email-formatted string in the JSON payload. If any email does not end with `@<SYNTHETIC_EMAIL_DOMAIN>`, execution throws an uncaught error and stops immediately—guaranteeing zero accidental writes of unmasked PII.
- **Partial Association Write Failures:** Both association write nodes (`Write Sandbox Company-Contact Associations` and `Write Sandbox Company-Deal Associations`) use `onError: continueRegularOutput` so a single invalid association pair does not discard the audit report for successfully seeded records.

---

## Troubleshooting

| Symptom | Likely Cause | Resolution |
| :--- | :--- | :--- |
| `Target Portal Guard Failed: Target portal accountType is "STANDARD"` | The Production HubSpot credential was bound to `Verify Target Sandbox Portal` instead of the Sandbox credential. | Rebind `Verify Target Sandbox Portal` and all write nodes to `YOUR_TARGET_SANDBOX_HUBSPOT_CREDENTIAL`. |
| `Safety Block: SANDBOX_HASH_SALT must be customized` | `DRY_RUN` was set to `false` while `SANDBOX_HASH_SALT` still held its default placeholder. | Set `SANDBOX_HASH_SALT` to a unique random secret in `.env` or pass `hash_salt` in the webhook body. |
| `400 Bad Request` on `Create Sandbox Deals` | A source `dealstage` internal ID does not exist in the Target Sandbox's `default` pipeline. | Add the source-to-sandbox stage ID mapping to `DEAL_STAGE_MAP_JSON`. |
| `403 Forbidden` on `Verify Target Sandbox Portal` | The Target Sandbox Private App token lacks account-info read access or is expired. | Regenerate the Target Sandbox Private App token with required CRM and account-info read scopes. |
| `PII Leak Guard Triggered` | A custom property or non-standard domain escaped transformation, or `SYNTHETIC_EMAIL_DOMAIN` was misconfigured. | Check `SYNTHETIC_EMAIL_DOMAIN` (must be a clean domain like `example.test` without `@`) and verify no custom email fields were added to the read lists without masking. |
| `0` Contacts or Deals seeded despite Companies succeeding | Source Companies had no associated Contacts/Deals, or `MAX_CONTACTS_PER_COMPANY` / `MAX_DEALS_PER_COMPANY` was set to `0`. | Increase `company_limit` or verify that your Source Companies have active v4 associations. |

---

## Repository Layout

```text
n8n-hubspot-cross-portal-sandbox-data-seeder-anonymizer/
├── workflow.json               # Importable n8n workflow with safety guards, HMAC anonymizer, and v4 batch sync
├── README.md                   # Complete architectural guide, setup instructions, and schema reference
├── DISCLAIMER.md               # Standalone liability limitation and CRM data governance disclaimer
├── LICENSE                     # MIT License (2026 dhRobin Systems)
├── CHANGELOG.md                # Semantic version history (Keep a Changelog format)
├── .env.example                # Sanitized environment variable template
├── .gitignore                  # Git ignore rules protecting .env files, credentials, and local artifacts
└── examples/
    └── sample-output.md        # Sanitized Dry-Run and Live Seed execution report examples
```

---

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  

---

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-cross-portal-sandbox-data-seeder-anonymizer`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

---

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
