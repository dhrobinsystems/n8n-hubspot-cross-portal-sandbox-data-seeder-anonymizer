# Sample Execution Outputs

This file illustrates sanitized execution payloads returned by the **Final Execution Output** node in both `DRY_RUN` mode (`DRY_RUN=true`) and `LIVE` mode (`DRY_RUN=false`).

---

## 1. Dry-Run Preview Output (`DRY_RUN=true`)

When `DRY_RUN=true`, the workflow verifies the Target Sandbox portal, reads a bounded subset from the Source portal, runs deterministic HMAC-SHA256 pseudonymization, passes the PII Leak Guard, and emits a preview report without executing any writes.

```json
{
  "status": "DRY_RUN_COMPLETED",
  "mode": "DRY_RUN",
  "runId": "sbx-seed-1796105160000",
  "startedAt": "2026-12-01T06:06:00.000Z",
  "completedAt": "2026-12-01T06:06:02.418Z",
  "targetPortal": {
    "portalId": "YOUR_SANDBOX_PORTAL_ID",
    "accountType": "SANDBOX",
    "timeZone": "America/New_York",
    "currency": "USD"
  },
  "piiAudit": {
    "scannedEmailTokens": 6,
    "leakedEmailTokens": 0,
    "syntheticDomain": "example.test"
  },
  "counts": {
    "companiesPrepared": 2,
    "contactsPrepared": 4,
    "dealsPrepared": 3,
    "companyContactAssocsPrepared": 4,
    "companyDealAssocsPrepared": 3,
    "mutationsExecuted": 0
  },
  "samplePreview": {
    "companies": [
      {
        "sourceId": "100001",
        "seedKey": "zzz_SBX_COMP_8f3a19c04e",
        "properties": {
          "name": "zzz_SBX_Account_8F3A19C04E",
          "domain": "sbx-8f3a19c04e.example.test",
          "industry": "COMPUTER_SOFTWARE",
          "numberofemployees": "120",
          "annualrevenue": "4850000",
          "city": "Austin",
          "state": "TX",
          "country": "United States",
          "phone": "+1-555-0142-88",
          "lifecyclestage": "customer",
          "description": "Anonymized sandbox clone of source company hash 8f3a19c04e. All PII stripped."
        }
      },
      {
        "sourceId": "100002",
        "seedKey": "zzz_SBX_COMP_3c71b04a9d",
        "properties": {
          "name": "zzz_SBX_Account_3C71B04A9D",
          "domain": "sbx-3c71b04a9d.example.test",
          "industry": "LOGISTICS_AND_SUPPLY_CHAIN",
          "numberofemployees": "340",
          "annualrevenue": "11200000",
          "city": "Chicago",
          "state": "IL",
          "country": "United States",
          "phone": "+1-555-0191-04",
          "lifecyclestage": "opportunity",
          "description": "Anonymized sandbox clone of source company hash 3c71b04a9d. All PII stripped."
        }
      }
    ],
    "contacts": [
      {
        "sourceId": "200001",
        "seedKey": "avery.mercer.4b91e02c7a11@example.test",
        "properties": {
          "email": "avery.mercer.4b91e02c7a11@example.test",
          "firstname": "Avery",
          "lastname": "Mercer [SBX]",
          "phone": "+1-555-0173-19",
          "mobilephone": "",
          "jobtitle": "VP of Operations",
          "lifecyclestage": "customer",
          "hs_lead_status": "OPEN",
          "city": "Austin",
          "state": "TX",
          "country": "United States"
        }
      },
      {
        "sourceId": "200002",
        "seedKey": "jordan.vance.9e04d18f3b22@example.test",
        "properties": {
          "email": "jordan.vance.9e04d18f3b22@example.test",
          "firstname": "Jordan",
          "lastname": "Vance [SBX]",
          "phone": "+1-555-0164-52",
          "mobilephone": "+1-555-0188-71",
          "jobtitle": "Director of Revenue Systems",
          "lifecyclestage": "opportunity",
          "hs_lead_status": "IN_PROGRESS",
          "city": "Chicago",
          "state": "IL",
          "country": "United States"
        }
      }
    ],
    "deals": [
      {
        "sourceId": "300001",
        "seedKey": "zzz_SBX_Opportunity_2D7E91B40A",
        "properties": {
          "dealname": "zzz_SBX_Opportunity_2D7E91B40A",
          "amount": "42500",
          "dealstage": "closedwon",
          "pipeline": "default",
          "closedate": "2026-10-15T00:00:00.000Z",
          "dealtype": "newbusiness",
          "description": "Anonymized sandbox deal clone (hash 2d7e91b40a)."
        }
      }
    ]
  }
}