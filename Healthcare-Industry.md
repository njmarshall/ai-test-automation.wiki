# Healthcare Industry Guide

> **Why Healthcare?**
> Healthcare is the fastest-growing technology sector in 2025-2026.
> Epic Systems, Kaiser Permanente, Anthem, CVS Health, and thousands
> of health tech startups are actively hiring Senior SETs and
> AI Test Engineers. This guide shows how `ai-test-automation`
> expands directly into this domain.

---

## Table of Contents

1. [Healthcare API Standards](#1-healthcare-api-standards)
2. [Key Industry Terminology](#2-key-industry-terminology)
3. [Common Healthcare APIs](#3-common-healthcare-apis)
4. [HIPAA Compliance in Testing](#4-hipaa-compliance-in-testing)
5. [Framework Expansion — Step by Step](#5-framework-expansion--step-by-step)
6. [Test Scenarios by Specialty](#6-test-scenarios-by-specialty)
7. [Async Patterns in Healthcare](#7-async-patterns-in-healthcare)
8. [Target Companies](#8-target-companies)

---

## 1. Healthcare API Standards

### HL7 FHIR (Fast Healthcare Interoperability Resources)

FHIR is the **dominant REST API standard** for healthcare data exchange.
Think of it as the OpenAPI spec of the healthcare world — every modern
EHR system exposes FHIR endpoints.

```
FHIR Base URL example:
https://api.hospital.com/fhir/R4/

Key FHIR resources (= API endpoints):
  GET  /Patient/{id}              ← patient demographics
  GET  /Encounter/{id}            ← visit / appointment
  GET  /Observation/{id}          ← lab results, vitals
  POST /Claim                     ← submit insurance claim
  GET  /Coverage/{id}             ← insurance coverage
  POST /PriorAuthorizationRequest ← request pre-approval
  GET  /MedicationRequest/{id}    ← prescriptions
  GET  /DiagnosticReport/{id}     ← radiology, pathology
```

**FHIR versions to know:**
- **FHIR R4** — current standard (2019), most widely adopted
- **FHIR R5** — latest (2023), emerging adoption
- **SMART on FHIR** — OAuth2 authorization layer for FHIR

### HL7 v2 (Legacy)

Older message-based standard still used in hospitals.
Not REST-based — uses pipe-delimited messages.
Less relevant for API testing but good to know exists.

### DICOM

Standard for medical imaging (X-rays, MRI, CT scans).
APIs handle image storage and retrieval.

---

## 2. Key Industry Terminology

### Clinical Terms

| Term | Definition | Testing Relevance |
|---|---|---|
| **EHR** | Electronic Health Record — complete patient history | Primary data source for most APIs |
| **EMR** | Electronic Medical Record — single provider's records | Subset of EHR |
| **PHI** | Protected Health Information — any identifiable patient data | Must be masked in test data |
| **NPI** | National Provider Identifier — unique doctor/hospital ID | Required field in many APIs |
| **MRN** | Medical Record Number — patient ID within a hospital | Key identifier in tests |
| **ADT** | Admit, Discharge, Transfer — patient movement events | Triggers downstream APIs |

### Coding Systems

| Code System | What it Codes | Example |
|---|---|---|
| **ICD-10** | Diagnosis codes | `J18.9` = Pneumonia |
| **CPT** | Procedure codes | `99213` = Office visit |
| **SNOMED CT** | Clinical concepts | `22298006` = Myocardial infarction |
| **LOINC** | Lab tests and observations | `2160-0` = Creatinine |
| **NDC** | Drug codes | `0069-3060-30` = Lipitor |
| **RxNorm** | Drug names normalized | `1049502` = Acetaminophen 325mg |

### Insurance / Billing Terms

| Term | Definition | Testing Relevance |
|---|---|---|
| **Prior Authorization** | Pre-approval from insurer before procedure | Async API pattern |
| **Claims Adjudication** | Insurer processing a submitted claim | Async, complex rules |
| **EOB** | Explanation of Benefits — claim decision document | Response validation |
| **Copay** | Fixed patient payment per visit | Amount validation |
| **Deductible** | Amount patient pays before insurance kicks in | Calculation testing |
| **EDI 837** | Electronic claim submission format | Legacy integration |
| **ERA / EDI 835** | Electronic remittance advice — payment notification | Async callback |

### Healthcare Specialties (for test data)

| Specialty | Key APIs | Test Data Needs |
|---|---|---|
| **Primary Care** | Patient, Encounter, Observation | Vitals, diagnoses |
| **Cardiology** | DiagnosticReport, Observation | EKG results, echo |
| **Radiology** | ImagingStudy, DiagnosticReport | DICOM references |
| **Pharmacy** | MedicationRequest, MedicationDispense | Drug codes, dosage |
| **Lab** | Observation, DiagnosticReport | LOINC codes, ranges |
| **Mental Health** | Encounter, CarePlan | Extra PHI sensitivity |

---

## 3. Common Healthcare APIs

### Patient API
```
GET  /Patient/{id}
POST /Patient
PUT  /Patient/{id}

Key fields:
  id           → MRN or system ID
  name         → [family, given]
  birthDate    → "YYYY-MM-DD"
  gender       → "male" | "female" | "other" | "unknown"
  identifier   → [{system: "MRN", value: "12345"}]
  address      → [{city, state, zip}]
```

### Encounter API (Visit / Appointment)
```
GET  /Encounter/{id}
POST /Encounter

Key fields:
  status       → "planned" | "in-progress" | "finished"
  class        → "AMB" (ambulatory) | "IMP" (inpatient)
  type         → CPT code for visit type
  subject      → reference to Patient
  period       → {start, end}
  participant  → [{individual: reference to Practitioner}]
```

### Claim API
```
POST /Claim
GET  /Claim/{id}
GET  /ClaimResponse/{id}   ← async result

Key fields:
  status       → "active" | "cancelled" | "draft"
  type         → "professional" | "institutional"
  patient      → reference to Patient
  provider     → NPI number
  diagnosis    → [{sequence, icd10Code}]
  procedure    → [{sequence, cptCode}]
  total        → {value, currency}
```

### Prior Authorization API
```
POST /PriorAuthorizationRequest
GET  /PriorAuthorizationRequest/{id}

Key fields:
  status       → "draft" | "submitted" | "approved" | "denied"
  patient      → reference to Patient
  provider     → NPI
  item         → [{cptCode, quantity, unitPrice}]
  insurer      → reference to Organization
```

---

## 4. HIPAA Compliance in Testing

**Critical rule: Never use real patient data in tests.**

HIPAA (Health Insurance Portability and Accountability Act) imposes
strict rules on PHI. Violations carry fines of $100 to $50,000 per
violation. Test environments must use synthetic data only.

### What the Framework Does

```java
// FhirTestDataFactory generates HIPAA-safe synthetic data

public static Patient syntheticPatient() {
    return Patient.builder()
        .id("TEST-" + faker.number().digits(8))  // fake MRN
        .familyName(faker.name().lastName())      // synthetic name
        .givenName(faker.name().firstName())      // synthetic name
        .birthDate(randomBirthDate())             // synthetic DOB
        .gender(randomGender())
        .zipCode(faker.address().zipCode())       // real format, fake value
        .build();
    // NEVER use real patient names, real SSNs, real DOBs
}
```

### Test Environment Rules

```
✅ DO:
  - Use synthetic patient generators (Synthea is industry standard)
  - Use clearly fake IDs prefixed with "TEST-"
  - Use de-identified data sets for load testing
  - Encrypt test databases at rest

❌ NEVER:
  - Copy real patient records to test environments
  - Use real SSNs, real DOBs combined with real names
  - Log PHI to plain text log files
  - Commit PHI to GitHub (even accidentally)
```

### Synthea — Industry Standard Test Data Tool

```bash
# Synthea generates realistic synthetic patient records
# Used by Epic, Cerner, and major health systems for testing
# https://github.com/synthetichealth/synthea

java -jar synthea.jar -p 100   # generate 100 synthetic patients
# Output: FHIR R4 JSON bundles ready for testing
```

---

## 5. Framework Expansion — Step by Step

### Step 1 — Add FHIR Models
```
api/src/main/java/com/aitesting/api/models/FhirModels.java
```

```java
public class FhirModels {

    @Data @Builder @NoArgsConstructor @AllArgsConstructor
    public static class Patient {
        private String   id;
        private String   familyName;
        private String   givenName;
        private String   birthDate;
        private String   gender;
        private String   zipCode;
        private String   mrn;
    }

    @Data @Builder @NoArgsConstructor @AllArgsConstructor
    public static class Encounter {
        private String   id;
        private String   status;
        private String   classCode;    // "AMB", "IMP"
        private String   patientRef;
        private String   periodStart;
        private String   periodEnd;
        private String   cptCode;
    }

    @Data @Builder @NoArgsConstructor @AllArgsConstructor
    public static class Claim {
        private String   id;
        private String   status;
        private String   patientRef;
        private String   providerNpi;
        private String   icd10Code;
        private String   cptCode;
        private Double   totalAmount;
    }

    @Data @Builder @NoArgsConstructor @AllArgsConstructor
    public static class PriorAuthRequest {
        private String   id;
        private String   status;
        private String   patientRef;
        private String   providerNpi;
        private String   cptCode;
        private Integer  quantity;
    }
}
```

### Step 2 — Add FHIR Test Data Factory
```
api/src/test/java/com/aitesting/api/healthcare/FhirTestDataFactory.java
```

```java
public class FhirTestDataFactory {

    // Standard adult patient — primary care visit
    public static Patient standardPatient() { ... }

    // Pediatric patient — age < 18
    public static Patient pediatricPatient() { ... }

    // Senior patient — age > 65 (Medicare eligible)
    public static Patient seniorPatient() { ... }

    // Inpatient encounter
    public static Encounter inpatientEncounter(String patientId) { ... }

    // Outpatient office visit
    public static Encounter outpatientEncounter(String patientId) { ... }

    // Professional claim — office visit
    public static Claim professionalClaim(String patientId) { ... }

    // Prior auth for elective procedure
    public static PriorAuthRequest priorAuthRequest(String patientId) { ... }
}
```

### Step 3 — Add Test Classes
```
api/src/test/java/com/aitesting/api/healthcare/
├── PatientTests.java
├── EncounterTests.java
├── ClaimTests.java
├── PriorAuthTests.java         ← async pattern
└── FhirTestDataFactory.java
```

### Step 4 — Register in testng.xml
```xml
<test name="Healthcare FHIR Tests">
    <classes>
        <class name="com.aitesting.api.healthcare.PatientTests"/>
        <class name="com.aitesting.api.healthcare.EncounterTests"/>
        <class name="com.aitesting.api.healthcare.ClaimTests"/>
        <class name="com.aitesting.api.healthcare.PriorAuthTests"/>
    </classes>
</test>
```

### Step 5 — Configure Healthcare Environment
```properties
# config/healthcare.properties
BASE_URL=https://hapi.fhir.org/baseR4
RESPONSE_TIME_SLA_MS=8000
```

```bash
ENV_NAME=healthcare mvn test -pl api -am
```

---

## 6. Test Scenarios by Specialty

### Primary Care
```java
// Happy path — create and retrieve patient
createPatient_validDemographics_returns201()
getPatientByMrn_existingPatient_returns200()
updatePatient_changeAddress_returns200()

// Boundary cases
createPatient_age0_newborn_returns201()
createPatient_age120_centenarian_returns201OrValidationError()

// Negative cases
createPatient_missingFamilyName_returns400()
createPatient_invalidGender_returns422()
getPatient_nonExistentMrn_returns404()
```

### Claims / Billing
```java
// Happy path
submitClaim_validProfessionalClaim_returns201()
getClaimStatus_submittedClaim_returnsProcessing()

// Async pattern — claims adjudication
submitClaim_pollUntilAdjudicated_returnsApprovedOrDenied()

// Business rules
submitClaim_expiredCoverage_returnsDenied()
submitClaim_invalidCptCode_returns422()
submitClaim_duplicateClaim_returns409Conflict()
```

### Prior Authorization (Async)
```java
// Full async flow
submitPriorAuth_electiveProcedure_pollUntilDecision()

// Decision validation
submitPriorAuth_urgentRequest_approvedWithin24Hours()
submitPriorAuth_experimentalProcedure_returnsDenied()
submitPriorAuth_missingClinicalNotes_returnsInformationRequired()
```

---

## 7. Async Patterns in Healthcare

Healthcare APIs are **heavily asynchronous** by design. Three patterns:

### Pattern 1 — Polling (Claims Adjudication)
```java
// Submit claim → poll until decision
Response submitResp = ApiClient.post("/Claim", claimPayload);
String claimId = submitResp.jsonPath().getString("id");

Response decision = AsyncApiClient.pollUntil(
    "/ClaimResponse?request=Claim/" + claimId,
    "outcome",
    "complete",
    300,   // 5 minutes max (claims can be slow)
    10     // poll every 10 seconds
);
```

### Pattern 2 — Webhooks (Prior Auth Callback)
```java
// Register callback URL → submit → wait for POST callback
String callbackUrl = "https://test-webhook.yourserver.com/callback";

Map<String, Object> authRequest = FhirTestDataFactory
    .priorAuthRequest(patientId);
authRequest.put("callbackUrl", callbackUrl);

ApiClient.post("/PriorAuthorizationRequest", authRequest);

// Wait for insurer to POST decision to callback URL
Map<String, Object> decision =
    AsyncApiClient.waitForWebhook(8089, 120);

Assert.assertEquals(decision.get("status"), "approved");
```

### Pattern 3 — Long Polling (Lab Results)
```java
// Order lab test → poll until resulted
Response orderResp = ApiClient.post(
    "/ServiceRequest", labOrderPayload);
String orderId = orderResp.jsonPath().getString("id");

// Labs can take hours — use longer timeout
Response result = AsyncApiClient.pollUntil(
    "/Observation?based-on=ServiceRequest/" + orderId,
    "status",
    "final",
    3600,  // 1 hour max for lab results
    60     // poll every minute
);
```

---

## 8. Target Companies

### Tier 1 — FAANG / Large Tech in Healthcare
| Company | Focus | Why Your Framework Fits |
|---|---|---|
| **Google Health** | AI diagnostics, FHIR APIs | AI + FHIR expertise |
| **Apple Health** | HealthKit, FHIR integration | Mobile health APIs |
| **Amazon Health** | One Medical, pharmacy | Large-scale API testing |
| **Microsoft Health** | Azure Health Data Services | Cloud FHIR platform |

### Tier 2 — Healthcare Technology Leaders
| Company | Focus | Why Your Framework Fits |
|---|---|---|
| **Epic Systems** | EHR market leader, MyChart | FHIR APIs, HL7 |
| **Cerner (Oracle)** | EHR, population health | FHIR R4 APIs |
| **Veeva Systems** | Life sciences, clinical trials | Regulatory API testing |
| **Athenahealth** | Practice management | Claims, billing APIs |

### Tier 3 — Health Insurance / Payers
| Company | Focus | Why Your Framework Fits |
|---|---|---|
| **Kaiser Permanente** | Integrated care | Claims, prior auth |
| **Anthem / Elevance** | Health insurance | Async claims adjudication |
| **CVS / Aetna** | Pharmacy + insurance | Payment + clinical APIs |
| **UnitedHealth / Optum** | Data analytics | Large-scale API testing |

### Tier 4 — Health Tech Startups (High Growth)
```
Olive AI, Ribbon Health, Commure, Particle Health,
Redox, Health Gorilla, 1upHealth, Smile CDR
```
> Startups move fast and need SETs who can build frameworks
> from scratch — exactly your profile.

---

## Key Talking Points for Healthcare Interviews

> *"I understand FHIR R4 resource structure and can design test
> suites for Patient, Encounter, Claim and Prior Authorization
> endpoints out of the box using my shared framework."*

> *"Healthcare APIs are heavily asynchronous — claims adjudication,
> prior authorization, lab results all use polling or webhook patterns.
> My AsyncApiClient handles these patterns with configurable timeouts
> and terminal state detection."*

> *"HIPAA compliance is built into my test data strategy — all patient
> data is synthetic, generated programmatically, never real PHI."*

> *"I can add a healthcare capstone to my framework in less than a day
> following the established playbook — models, test data factory,
> test classes, testng.xml registration."*
