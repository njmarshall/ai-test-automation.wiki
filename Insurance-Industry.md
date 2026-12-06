# Insurance Industry Guide

> **Why Insurance?**
> Insurance technology is one of the highest-paying sectors for
> Senior SETs. Finix, Salesforce, and hundreds of insurtech startups
> need engineers who understand policy, claims, and async workflows.
> This capstone is **complete** — 28 tests passing.

---

## Capstone Status

```
✅ COMPLETE — 28 tests, 0 failures

QuoteTests  (11 tests) — WireMock mock server
PolicyTests  (8 tests) — WireMock mock server
ClaimsTests  (8 tests) — WireMock + async polling
```

---

## Table of Contents

1. [Insurance API Domain](#1-insurance-api-domain)
2. [Key Industry Terminology](#2-key-industry-terminology)
3. [Test Coverage Matrix](#3-test-coverage-matrix)
4. [Framework Components](#4-framework-components)
5. [WireMock Architecture](#5-wiremock-architecture)
6. [Async Patterns in Insurance](#6-async-patterns-in-insurance)
7. [Target Companies](#7-target-companies)

---

## 1. Insurance API Domain

Insurance APIs follow a predictable lifecycle:

```
1. Quote    → applicant submits details → get premium estimate
2. Policy   → bind approved quote → active coverage begins
3. Claims   → incident occurs → FNOL → adjudication → payment
```

All three stages are tested in this capstone.

---

## 2. Key Industry Terminology

| Term | Definition | Test Relevance |
|---|---|---|
| **FNOL** | First Notice of Loss — initial claim report | POST /claims happy path |
| **Quote** | Premium estimate based on applicant risk | POST /quotes |
| **Bind** | Convert approved quote to active policy | POST /policies |
| **Adjudication** | Insurer reviews and pays/denies claim | Async polling |
| **MVR** | Motor Vehicle Record check (async) | pollUntil pattern |
| **Deductible** | Amount policyholder pays before coverage | 250/500/1000/2000 |
| **Premium** | Monthly/annual cost of coverage | premiumIsPositive() |

---

## 3. Test Coverage Matrix

### QuoteTests (11 tests)

| Test | Scenario | Expected |
|---|---|---|
| `createQuote_standardApplicant` | Low risk, age 35 | 200 approved |
| `createQuote_teenDriver` | Age 18, higher risk | 200, premium > standard |
| `createQuote_highRisk` | 3 accidents | 200, referred/declined |
| `createQuote_validDeductibles` | 250/500/1000/2000 | 200 × 4 (data-driven) |
| `createQuote_missingApplicant` | null applicant | 400 |
| `createQuote_invalidCoverage` | bad coverage type | 400 |
| `createQuote_underageDriver` | age 15 | 422 |
| `getQuoteById_found` | existing quote | 200 |
| `getQuoteById_notFound` | ghost ID | 404 |

### PolicyTests (8 tests)

| Test | Scenario | Expected |
|---|---|---|
| `bindPolicy_approvedQuote` | valid quote → bind | 201 active |
| `bindPolicy_annualVsMonthly` | annual cheaper than 12×monthly | comparison |
| `bindPolicy_invalidQuoteId` | ghost quote | 404 |
| `bindPolicy_backdatedDate` | past effective date | 400 |
| `getPolicyById_found` | active policy | 200 |
| `getPolicyById_notFound` | ghost ID | 404 |
| `cancelPolicy_active` | cancel active | 200 cancelled |
| `cancelPolicy_alreadyCancelled` | cancel cancelled | 409 |

### ClaimsTests (8 tests)

| Test | Scenario | Expected |
|---|---|---|
| `fileClaim_validFnol` | valid FNOL | 201 open |
| `fileClaim_missingPolicyId` | no policy ref | 400 |
| `fileClaim_invalidPolicyId` | ghost policy | 404 |
| `getClaimById_found` | existing claim | 200 |
| `getClaimById_notFound` | ghost ID | 404 |
| `claimAdjudication_pollUntilApproved` | async poll | approved |
| `closeClaim_openClaim` | close open claim | 200 closed |
| `closeClaim_alreadyClosed` | close closed claim | 409 |

---

## 4. Framework Components

```
InsuranceModels.java
  api/src/main/java/com/aitesting/api/models/
  → QuoteRequest, PolicyRequest, Applicant, Vehicle

InsuranceTestDataFactory.java
  api/src/test/java/com/aitesting/api/insurance/
  → CRTP subclass of TestDataFactory<InsuranceTestDataFactory>
  → standardQuoteRequest()    ← age 35, 0 accidents
  → teenDriverQuoteRequest()  ← age 18, higher premium
  → highRiskQuoteRequest()    ← age 28, 3 accidents
  → seniorDriverQuoteRequest() ← age 75
  → luxuryVehicleQuoteRequest() ← BMW M5
  → missingApplicantQuoteRequest() ← null applicant
  → invalidCoverageQuoteRequest()  ← bad coverage type
  → bindPolicyRequest()
  → backdatedPolicyRequest()

InsuranceResponseValidator.java
  api/src/test/java/com/aitesting/api/insurance/
  → CRTP subclass of ResponseValidator<InsuranceResponseValidator>
  → hasQuoteId(), hasApprovedStatus(), isNotApproved()
  → premiumIsPositive(), premiumGreaterThan()
  → hasValidDeductible(), hasValidCoverageType()
  → hasPolicyId(), isPolicyActive(), isPolicyCancelled()
  → hasClaimId(), hasValidClaimStatus(), claimAmountIsPositive()
  → hasCompleteQuoteStructure()
  → hasCompletePolicyStructure()
  → hasCompleteClaimStructure()
```

---

## 5. WireMock Architecture

All Insurance tests use WireMock — no real Insurance API exists publicly.

```
Why WireMock for Insurance?
  → Insurance APIs are proprietary — no public sandbox
  → Deterministic responses — no flakiness from real servers
  → Test error scenarios (500s, timeouts, conflicts)
  → Test async patterns (adjudication polling)
  → Industry-standard contract testing approach

WireMock lifecycle in test classes (one WireMock server per class):
  @BeforeClass  → wireMock = WireMockHelper.startFor(getClass())
                  api = ApiClientFactory.forWireMock(wireMock.port())
  @BeforeMethod → wireMock.reset()  ← clean state per test
  @Test         → stub → call → assert
  @AfterClass   → wireMock.stop()
```

### Key WireMock Rule

**Start the class's own WireMock server first, then pass its port to `ApiClientFactory.forWireMock(int port)`.**

```java
// In @BeforeClass:
wireMock = WireMockHelper.startFor(getClass());
api = ApiClientFactory.forWireMock(wireMock.port());
```

`WireMockHelper.startFor(getClass())` starts a new `WireMockServer` on a
free port chosen by the OS and returns the instance. `wireMock.port()`
only knows the port once the server has started, so the client must be
created after `startFor`.

Each class owns its server: `reset()` in `@BeforeMethod` and `stop()` in
`@AfterClass` only touch that class's server, so test classes running in
parallel never wipe or stop each other's stubs.

---

## 6. Async Patterns in Insurance

### Claims Adjudication Polling

```java
// Stub polling scenario: 2 processing steps then approved
WireMockHelper.stubPolling(
    "/claims/" + CLAIM_ID,
    """{"claimId": "CLM-123", "status": "investigating"}""",
    """{"claimId": "CLM-123", "status": "approved",
        "paidAmount": 7650.00}""",
    2  // 2 processing responses before final
);

// Poll until approved
Response result = AsyncApiClient.pollUntil(
    api,
    "/claims/" + CLAIM_ID,
    "status",
    "approved",
    30,  // 30s timeout
    1    // 1s interval
);

InsuranceResponseValidator.from(result)
    .statusCode(200)
    .fieldEquals("status", "approved")
    .claimAmountIsPositive();
```

---

## 7. Target Companies

### Insurtech Companies
| Company | Focus | Framework Fit |
|---|---|---|
| **Finix** | Payment infrastructure | Claims, payments |
| **Lemonade** | AI-powered insurance | Automated claims |
| **Root Insurance** | Telematics, auto | Quote API testing |
| **Oscar Health** | Health insurance | Prior auth, claims |
| **Coalition** | Cyber insurance | Risk assessment APIs |

### Traditional Carriers
| Company | Focus | Framework Fit |
|---|---|---|
| **Salesforce** | CRM + insurance cloud | API test automation |
| **Guidewire** | Insurance platform | PolicyCenter, ClaimCenter |
| **Duck Creek** | P&C insurance software | Policy, billing APIs |

### Key Talking Points

> *"I built an Insurance API capstone with 28 tests covering
> the full policy lifecycle — quote, bind, and claims.
> All tests run against WireMock because no public Insurance
> API exists. ClaimsTests includes an async adjudication
> polling scenario using AsyncApiClient, simulating real
> payer adjudication workflows."*
