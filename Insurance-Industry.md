# Insurance Industry Guide

> **Why Insurance?**
> Insurance technology (InsurTech) is a multi-billion dollar sector
> with massive API testing needs. Companies like Lemonade, Root,
> Hippo, and traditional carriers like Allstate and State Farm are
> all modernizing their API platforms and hiring Senior SETs actively.

---

## Table of Contents

1. [Insurance API Landscape](#1-insurance-api-landscape)
2. [Key Industry Terminology](#2-key-industry-terminology)
3. [Lines of Business](#3-lines-of-business)
4. [Common Insurance APIs](#4-common-insurance-apis)
5. [Framework Expansion — Step by Step](#5-framework-expansion--step-by-step)
6. [Test Scenarios by Line of Business](#6-test-scenarios-by-line-of-business)
7. [Async Patterns in Insurance](#7-async-patterns-in-insurance)
8. [Target Companies](#8-target-companies)

---

## 1. Insurance API Landscape

Modern insurance companies expose REST APIs for:

```
Quote Generation      → calculate premium for applicant
Policy Binding        → convert approved quote to active policy
Claims Filing         → submit and track claims
Payment Processing    → collect premiums, issue refunds
Third-Party Data      → credit checks, driving records, fraud detection
Document Generation   → policy documents, EOB, certificates
```

### Industry Standards to Know

| Standard | What it is | Relevance |
|---|---|---|
| **ACORD** | Insurance data standards | Common message formats |
| **IIABA** | Independent insurance standards | Agency integrations |
| **ISO** | Risk classification standards | Underwriting rules |
| **NAIC** | State regulatory compliance | Required fields by state |

---

## 2. Key Industry Terminology

### Underwriting Terms

| Term | Definition | Testing Relevance |
|---|---|---|
| **Underwriting** | Process of evaluating risk to set premium | Core quote API logic |
| **Risk Score** | Numerical assessment of applicant risk | Boundary value testing |
| **Actuarial** | Statistical risk calculation | Premium calculation tests |
| **Adverse Selection** | High-risk applicants seeking coverage | Edge case scenarios |
| **Subrogation** | Insurer recovering costs from third party | Claims workflow |

### Policy Terms

| Term | Definition | Testing Relevance |
|---|---|---|
| **Premium** | Amount policyholder pays | Calculation validation |
| **Deductible** | Amount paid before insurance covers | Boundary: 250/500/1000/2000 |
| **Coverage Limit** | Maximum payout per claim | Boundary value testing |
| **Endorsement** | Policy modification/add-on | PUT /policy/{id} tests |
| **Exclusion** | What policy does NOT cover | Negative test scenarios |
| **Binder** | Temporary proof of coverage | POST /binder tests |
| **Declarations Page** | Summary of policy terms | GET /policy/{id} validation |

### Claims Terms

| Term | Definition | Testing Relevance |
|---|---|---|
| **FNOL** | First Notice of Loss — initial claim report | POST /claims |
| **Adjuster** | Person who evaluates claim | Assignment workflow |
| **Adjudication** | Claim evaluation process | Async pattern |
| **Subrogation** | Recovery from at-fault party | Claims lifecycle |
| **Total Loss** | Vehicle/property beyond repair | Decision validation |
| **Salvage** | Value recovered from total loss | Calculation testing |

---

## 3. Lines of Business

### Personal Auto Insurance
```
Key APIs: quote, bind, policy, claims, MVR check
Test data: vehicle year/make/model, driver age, zip code
Key boundaries: age 16 (minimum), age 25 (rate change),
                age 75 (senior surcharge), 3+ accidents
Async patterns: MVR (Motor Vehicle Record) check,
                claims adjudication
```

### Homeowners Insurance
```
Key APIs: quote, bind, policy, claims, property inspection
Test data: property value, square footage, year built, zip code
Key boundaries: flood zone, fire district, roof age
Async patterns: property inspection scheduling,
                catastrophe claims processing
```

### Life Insurance
```
Key APIs: application, underwriting, policy, beneficiary
Test data: age, health history, smoking status, coverage amount
Key boundaries: age 18 (minimum), age 85 (maximum issue age),
                coverage amount $100K to $10M
Async patterns: medical exam scheduling,
                underwriting decision (can take days)
```

### Commercial Insurance
```
Key APIs: business quote, workers comp, liability, claims
Test data: business type, employee count, revenue, location
Key boundaries: employee count thresholds, revenue tiers
Async patterns: loss run requests, audit results
```

---

## 4. Common Insurance APIs

### Quote API
```
POST /quotes
Request:
  applicant: {firstName, lastName, dob, licenseNumber,
              yearsLicensed, accidentsLast3Years, zipCode}
  vehicle:   {year, make, model, vin, annualMileage,
              primaryUse, antiTheft, safetyFeatures}
  coverage:  {type, deductible, addOns[]}

Response:
  quoteId:        "QT-2025-001234"
  status:         "approved" | "referred" | "declined"
  monthlyPremium: 127.50
  annualPremium:  1402.50
  expiresAt:      "2025-04-22T00:00:00Z"
```

### Policy API
```
POST /policies                  ← bind quote to policy
GET  /policies/{id}             ← retrieve policy
PUT  /policies/{id}             ← update policy
PATCH /policies/{id}/cancel     ← cancel policy
PATCH /policies/{id}/reinstate  ← reinstate cancelled policy

Response:
  policyId:       "POL-2025-056789"
  status:         "active" | "cancelled" | "expired"
  effectiveDate:  "2025-03-23"
  expirationDate: "2026-03-23"
  premium:        1402.50
```

### Claims API
```
POST /claims                    ← FNOL — first notice of loss
GET  /claims/{id}               ← claim status
POST /claims/{id}/documents     ← upload supporting docs
PATCH /claims/{id}/close        ← close resolved claim

Response:
  claimId:        "CLM-2025-789012"
  status:         "open" | "investigating" | "approved"
                | "denied" | "closed"
  incidentDate:   "2025-03-20"
  claimAmount:    8500.00
  paidAmount:     7650.00  (after deductible)
```

### Third-Party Integration APIs (Async)
```
POST /mvr-check                 ← motor vehicle record
POST /credit-check              ← credit score pull
POST /clue-report               ← claims history report
POST /fraud-check               ← fraud blacklist check

All return 202 Accepted + jobId
Poll: GET /jobs/{jobId} until status = "complete"
```

---

## 5. Framework Expansion — Step by Step

The Insurance capstone is **already partially built** in this framework.
Here is the complete state and what remains:

### Already Built ✅
```
api/src/main/java/com/aitesting/api/models/
└── InsuranceModels.java        ← QuoteRequest, QuoteResponse,
                                   PolicyRequest, PolicyResponse,
                                   Applicant, Vehicle

api/src/test/java/com/aitesting/api/insurance/
├── InsuranceTestDataFactory.java  ← standard, teen, senior,
│                                     high-risk, luxury profiles
├── QuoteTests.java               ← 13 tests: happy path,
│                                    boundaries, negatives
└── PolicyTests.java              ← 8 tests: bind, cancel,
                                     conflict detection
```

### To Add Next 🔜
```
api/src/test/java/com/aitesting/api/insurance/
├── ClaimsTests.java              ← FNOL, status, documents
├── AsyncInsuranceTests.java      ← MVR check, credit check,
│                                    fraud check (polling)
└── InsuranceModels additions:
    ├── Claim.java
    ├── MvrCheckRequest.java
    └── CreditCheckRequest.java
```

### Claims Test Class Structure
```java
@Epic("Insurance API")
@Feature("Claims Endpoint")
public class ClaimsTests {

    @Test
    public void fileClaim_validFnol_returns201() { ... }

    @Test
    public void getClaimStatus_openClaim_returns200() { ... }

    @Test
    public void fileClaim_beforePolicyEffectiveDate_returns422() { ... }

    @Test
    public void fileClaim_expiredPolicy_returns422() { ... }

    @Test
    public void closeClaim_resolvedClaim_returns200() { ... }
}
```

---

## 6. Test Scenarios by Line of Business

### Auto Insurance — Quote Boundaries
```java
// Age boundaries
createQuote_age16_minimumDrivingAge()         // should succeed
createQuote_age15_belowMinimum_returns422()   // should fail
createQuote_age25_rateDropBoundary()          // premium drops at 25
createQuote_age75_seniorSurcharge()           // premium rises at 75

// Accident history
createQuote_0accidents_cleanRecord()          // lowest premium
createQuote_1accident_singleIncident()        // moderate increase
createQuote_3accidents_highRisk_referred()    // referred/declined

// Vehicle boundaries
createQuote_vehicleAge1_newCar()              // new car discount
createQuote_vehicleAge20_oldCar()             // no comprehensive
createQuote_luxuryVehicle_premiumUplift()     // higher premium

// Deductible options (data-driven)
@DataProvider
{ 250 }, { 500 }, { 1000 }, { 2000 }          // all valid
{ 750 } → 400 Bad Request                     // invalid value
```

### Homeowners — Property Boundaries
```java
createQuote_newConstruction_discounted()
createQuote_roofAge30years_surcharge()
createQuote_floodZone_requiresRider()
createQuote_fireDistrict5_higherPremium()
createQuote_propertyValue500k_withinLimits()
createQuote_propertyValue5m_requiresUnderwriterReview()
```

---

## 7. Async Patterns in Insurance

### MVR Check (Motor Vehicle Record)
```java
@Test
@Description("MVR check async — verify clean driving record")
public void mvrCheck_cleanDriver_noViolations() {

    // Submit MVR check request
    Map<String, Object> request = Map.of(
        "licenseNumber", "A1234567",
        "stateCode",     "CA",
        "dob",           "1990-01-15"
    );

    Response submitResp = ApiClient.post("/mvr-check", request);
    ResponseValidator.from(submitResp).statusCode(202);

    String jobId = submitResp.jsonPath().getString("jobId");

    // Poll until MVR check completes (typically 2-10 seconds)
    Response result = AsyncApiClient.pollUntil(
        "/jobs/" + jobId,
        "status",
        "complete",
        30,   // 30 second timeout
        2     // poll every 2 seconds
    );

    ResponseValidator.from(result)
        .statusCode(200)
        .fieldEquals("violations", 0)
        .fieldEquals("accidents", 0)
        .hasField("licenseStatus");
}
```

### Credit Check (Financial History)
```java
@Test
@Description("Credit check async — verify credit score affects premium")
public void creditCheck_goodCredit_lowerPremium() {

    Response submitResp = ApiClient.post("/credit-check",
        Map.of("ssn", "XXX-XX-1234",   // masked for HIPAA-equivalent PCI
               "dob", "1985-06-20",
               "zipCode", "94105"));

    String jobId = submitResp.jsonPath().getString("jobId");

    // Credit checks typically 5-15 seconds
    Response result = AsyncApiClient.pollUntil(
        "/jobs/" + jobId, "status", "complete", 60, 3);

    int creditScore = result.jsonPath().getInt("creditScore");
    AllureHelper.parameter("Credit Score", creditScore);

    Assert.assertTrue(creditScore >= 700,
        "Good credit applicant should score 700+");
}
```

### Fraud Blacklist Check
```java
@Test
@Description("Fraud check — verify applicant not on blacklist")
public void fraudCheck_cleanApplicant_notBlacklisted() {

    Response submitResp = ApiClient.post("/fraud-check",
        InsuranceTestDataFactory.standardApplicant());

    String jobId = submitResp.jsonPath().getString("jobId");

    Response result = AsyncApiClient.pollUntil(
        "/jobs/" + jobId, "status", "complete", 15, 2);

    ResponseValidator.from(result)
        .fieldEquals("blacklisted", false)
        .fieldEquals("fraudScore", 0);
}
```

---

## 8. Target Companies

### InsurTech Leaders (High Growth)
| Company | Focus | Why Your Framework Fits |
|---|---|---|
| **Lemonade** | AI-first insurance | AI + API testing expertise |
| **Root Insurance** | Telematics, auto | Async MVR/telematic APIs |
| **Hippo** | Smart home insurance | IoT + property APIs |
| **Openly** | Independent agents | Quote/bind platform |
| **Next Insurance** | Small business | Commercial API complexity |

### Traditional Carriers (Modernizing)
| Company | Focus | Why Your Framework Fits |
|---|---|---|
| **State Farm** | Personal auto/home | Legacy + modern API testing |
| **Allstate** | Auto, home, life | Large-scale test automation |
| **Progressive** | Auto insurance | Telematics, API-first |
| **USAA** | Military members | High-quality engineering culture |
| **Nationwide** | Multi-line | Framework scalability |

### Insurance Technology Platforms
| Company | Focus | Why Your Framework Fits |
|---|---|---|
| **Majesco** | Insurance platform | API testing at platform level |
| **Guidewire** | Claims/policy systems | Enterprise API testing |
| **Duck Creek** | P&C insurance platform | Complex workflow testing |
| **Applied Systems** | Agency management | Integration API testing |

---

## Key Talking Points for Insurance Interviews

> *"I have built a complete insurance quote and policy test suite
> covering standard, teen, senior, and high-risk applicant profiles
> with data-driven deductible boundary testing — 21 tests total."*

> *"Insurance APIs are inherently asynchronous — MVR checks, credit
> pulls, fraud checks, and claims adjudication all use polling patterns.
> My AsyncApiClient handles these with configurable timeouts and
> terminal state detection."*

> *"I understand insurance underwriting boundaries — age thresholds,
> accident history scoring, deductible validation, coverage type
> enum validation — and have written specific tests for each."*

> *"My InsuranceTestDataFactory generates domain-specific profiles
> including high-risk applicants, luxury vehicles, and backdated
> policy scenarios for negative testing."*
