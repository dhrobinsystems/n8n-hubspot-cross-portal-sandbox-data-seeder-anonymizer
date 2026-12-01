```markdown
# Disclaimer & Liability Limitation

**Repository:** `n8n-hubspot-cross-portal-sandbox-data-seeder-anonymizer`  
**Copyright:** © 2026 dhRobin Systems

---

## 1. Educational & Architectural Demonstration Purpose

All n8n workflows, JavaScript transformations, schemas, configuration templates, and documentation provided in this repository are published strictly for educational, reference, and architectural demonstration purposes. They do not constitute legal, compliance, privacy, security, or professional consulting advice.

---

## 2. No Warranty & Limitation of Liability

THE SOFTWARE AND WORKFLOW DEFINITIONS ARE PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, DATA ACCURACY, OR NON-INFRINGEMENT.

In no event shall the author or **dhRobin Systems** be liable for any direct, indirect, incidental, special, exemplary, or consequential damages (including, but not limited to, unintended writes to production CRM portals, corruption or deletion of CRM records, exposure of personally identifiable information, API rate-limit exhaustion, unintended outbound emails or Slack notifications, business interruption, or regulatory penalties) arising in any way out of the use, misconfiguration, or inability to use this software, even if advised of the possibility of such damage.

---

## 3. CRM Data Mutation, Cross-Portal & Anonymization Risks

Cross-portal CRM synchronization and data anonymization carry significant operational and privacy risks:

- **Cross-Portal Credential Misbinding:** Connecting a production HubSpot Private App token to a target write node can create synthetic records or overwrite properties in a live production portal. Always verify credential bindings, restrict Source tokens to read-only scopes, and keep `REQUIRE_SANDBOX_ACCOUNT_TYPE=true` and `TARGET_SANDBOX_PORTAL_ID` configured.
- **Custom Property & Free-Text PII Exposure:** If you modify the workflow to read additional custom properties, notes, call transcripts, or free-text fields from production records, those fields may contain unmasked PII unless explicitly transformed in the anonymization layer.
- **Downstream Automation Side Effects:** Seeding records into a Sandbox portal may trigger active HubSpot workflows, webhooks, lead-routing rules, or third-party integrations connected to that Sandbox. Audit and pause unintended downstream integrations in the Target Sandbox prior to seeding.

---

## 4. User Compliance & Operational Responsibility

By downloading, importing, modifying, or executing any asset from this repository, you acknowledge and agree that you are solely responsible for:

1. **Privacy & Data Protection Compliance:** Ensuring that your extraction, pseudonymization, and sandbox testing practices comply with all applicable privacy laws, data-processing agreements, and internal security policies (including GDPR, CCPA/CPRA, HIPAA, and CASL).
2. **Salt & Secret Management:** Generating and rotating a cryptographically strong `SANDBOX_HASH_SALT` and securing all HubSpot and Slack credentials within an encrypted secret manager.
3. **Staged Validation:** Validating all changes with `DRY_RUN=true` and small batch limits (`company_limit <= 5`) in an isolated Developer or Enterprise Sandbox before scaling execution volume.
4. **Provider Terms of Service:** Complying with all API rate limits, acceptable use policies, and terms of service established by HubSpot, n8n, Slack, and any other connected platform.