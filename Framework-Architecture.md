# Framework Architecture

> A deep dive into the design decisions, component breakdown,
> and debug walkthrough of the `ai-test-automation` framework.

---

## Table of Contents

1. [High-Level Architecture](#1-high-level-architecture)
2. [Module Breakdown](#2-module-breakdown)
3. [Shared Library — Component by Component](#3-shared-library--component-by-component)
4. [Design Patterns](#4-design-patterns)
5. [Test Execution Flow — Debug Walkthrough](#5-test-execution-flow--debug-walkthrough)
6. [Configuration System](#6-configuration-system)
7. [AI Test Generation Pipeline](#7-ai-test-generation-pipeline)
8. [Reporting Pipeline](#8-reporting-pipeline)
9. [CI/CD Pipeline](#9-cicd-pipeline)
10. [Adding New Features to Shared](#10-adding-new-features-to-shared)

---

## 1. High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    INPUT LAYER                          │
│   OpenAPI Spec · Postman Collection · API Traffic       │
└─────────────────────────┬───────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────┐
│              AI TEST GENERATION ENGINE                  │
│   Spec Parser → LLM Reasoner → Coverage Analyzer       │
│              TestGenerator.java                         │
└─────────────────────────┬───────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────┐
│                  SHARED LIBRARY                         │
│  config/ · http/ · assertions/ · dataprovider/          │
│  reporting/ · ai/                                       │
└─────────────────────────┬───────────────────────────────┘
                          │ (used by)
┌─────────────────────────▼───────────────────────────────┐
│               API TEST SUITES (capstones)               │
│   petstore/ · insurance/ · healthcare/ · payment/       │
└─────────────────────────┬───────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────┐
│            EXECUTION + REPORTING LAYER                  │
│   TestNG · Maven Surefire · Allure · GitHub Pages       │
└─────────────────────────┬───────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────┐
│                  CI/CD PIPELINE                         │
│   GitHub Actions · PR Gate · Artifact Storage           │
└─────────────────────────────────────────────────────────┘
```

---

## 2. Module Breakdown

The project is a **Maven multi-module build** with two modules:

```
ai-test-automation/          ← root pom.xml (parent)
├── shared/                  ← Module 1: framework library
│   └── pom.xml              ← depends on: restassured, allure,
│                               jackson, okhttp, faker, lombok
└── api/                     ← Module 2: test suites
    └── pom.xml              ← depends on: shared (local jar),
                                testng, mockito, lombok
```

### Why Two Modules?

```
shared/ compiles to shared-1.0.0-SNAPSHOT.jar
  → installed to ~/.m2/repository/com/aitesting/shared/

api/ declares shared as a dependency
  → Maven resolves it from local .m2 repository
  → api/ tests can import any shared class

Result:
  → shared/ never imports from api/  (one-way dependency)
  → api/ imports freely from shared/ (clean separation)
  → Future modules (ui/) also depend on shared/
```

### Build Order

Maven always respects dependency order:

```
mvn install -pl shared -am -DskipTests
  Step 1: builds shared/ → installs jar to .m2

mvn test -pl api -am
  Step 1: builds shared/ (already cached)
  Step 2: builds api/ using shared jar
  Step 3: runs tests
```

---

## 3. Shared Library — Component by Component

### `config/EnvConfig.java`

**Purpose:** Single source of truth for all configuration values.

**How it works:**
```
Priority order (highest to lowest):
  1. System environment variables  ← CI/CD secrets
  2. ENV_NAME-specific .properties ← e.g. staging.properties
  3. config/default.properties     ← local development fallback

Static initializer fires ONCE at JVM startup:
  → reads ENV_NAME env var (default: "default")
  → loads config/default.properties
  → overlays config/{ENV_NAME}.properties if exists
  → all values cached in static Properties object
```

**Key methods:**
```java
EnvConfig.get("BASE_URL")                    // String
EnvConfig.get("BASE_URL", "http://default")  // String with fallback
EnvConfig.getInt("TIMEOUT_MS", 5000)         // int with fallback
EnvConfig.getBoolean("LOG_ALL", false)       // boolean with fallback
```

**Debug tip:** Set breakpoint in `loadProperties()` to inspect
what gets loaded. If BASE_URL is wrong, it's always an EnvConfig issue.

---

### `config/BaseConfig.java`

**Purpose:** Typed, named constants — no magic strings in tests.

```java
// Instead of tests doing:
String url = EnvConfig.get("BASE_URL", "https://...");

// Tests use:
BaseConfig.BASE_URL              // already resolved
BaseConfig.REQUEST_TIMEOUT_MS    // already parsed to int
BaseConfig.RESPONSE_TIME_SLA_MS  // already parsed to long
BaseConfig.LLM_API_KEY           // already resolved
```

**Why this matters:** If a config key is renamed, you fix it in
one place (BaseConfig) not in 50 test classes.

---

### `http/ApiClient.java`

**Purpose:** Single HTTP entry point — Facade pattern over RestAssured.

**Initialization (fires once):**
```java
static {
    BASE_SPEC = new RequestSpecBuilder()
        .setBaseUri(BaseConfig.BASE_URL)        // from config
        .setContentType(ContentType.JSON)
        .setAccept(ContentType.JSON)
        .setConfig(timeoutConfig)               // from config
        .addFilter(new AllureRestAssured())     // auto-capture
        .build();
    // Auth injected here if API_KEY or BEARER_TOKEN configured
}
```

**All tests use these four methods:**
```java
ApiClient.get("/pet/1")
ApiClient.get("/pet/findByStatus", Map.of("status", "available"))
ApiClient.post("/pet", petPayload)
ApiClient.put("/pet", updatedPetPayload)
ApiClient.patch("/pet/1/status", statusPayload)
ApiClient.delete("/pet/1")

// Advanced — full RestAssured access when needed:
ApiClient.given()
    .header("X-Custom", "value")
    .multiPart("file", fileBytes)
    .post("/upload");
```

**What tests NEVER do:**
```java
// Tests never touch RestAssured directly — ApiClient is the wall
RestAssured.given()...  // ← never in test classes
```

---

### `http/AuthHelper.java`

**Purpose:** Injects authentication per-request for multi-auth scenarios.

```java
// Default auth (from BaseConfig)
AuthHelper.withDefaultAuth(ApiClient.given()).get("/protected");

// Explicit Bearer token (multi-user tests)
AuthHelper.withBearer("user-token", ApiClient.given()).get("/me");

// Test 401 flows — strip all auth
AuthHelper.noAuth(ApiClient.given()).get("/protected");
// → expect 401
```

---

### `assertions/ResponseValidator.java`

**Purpose:** Fluent chainable assertion API — no raw Hamcrest in tests.

**Fluent chain example:**
```java
ResponseValidator.from(response)
    .statusCode(200)          // HTTP status
    .withinSla()              // response time <= BaseConfig.SLA
    .contentType("application/json")
    .hasField("id")           // JSON path exists + not null
    .fieldEquals("name", "Buddy")
    .fieldContains("status", "avail")
    .listIsNotEmpty("tags")
    .listSize("photoUrls", 1)
    .matchesSchema("schemas/pet-schema.json");
```

**Every method returns `this`** — that's the Fluent Interface pattern.
Each assertion throws `AssertionError` with a descriptive message on failure.

**Debug tip:** When a test fails, the AssertionError message tells you
exactly which assertion failed and what the actual value was.

---

### `dataprovider/TestDataFactory.java`

**Purpose:** Generates realistic random test data using Java Faker.

**Why random data?**
```
Fixed data:  "Buddy" always → tests may pass due to cached state
Random data: "Buddy-482916" → tests are truly independent

Random data guarantees:
  → No test depends on data created by another test
  → Tests are safe to run in parallel
  → No cleanup of fixed records needed between runs
```

**Key methods — generic only (all projects):**
```java
// ── Identity ──────────────────────────────────────────────────
TestDataFactory.randomId()            // 1 to 999999 (long)
TestDataFactory.randomEmail()         // realistic email address
TestDataFactory.randomPhone()         // US-style phone number
TestDataFactory.randomFullName()      // first + last name
TestDataFactory.randomUsername()      // lowercase, no spaces
TestDataFactory.randomString(length)  // alphanumeric string
TestDataFactory.randomUuid()          // UUID string

// ── Boundary / Negative ───────────────────────────────────────
TestDataFactory.nonExistentId()       // 999999999L (always 404)
TestDataFactory.oversizedString()     // 5000 chars (field limit test)
TestDataFactory.sqlInjectionPayload() // SQL injection security test
TestDataFactory.xssPayload()          // XSS security test
```

**Industry-specific factories (in each capstone):**
```java
// PetStore — api/petstore/PetTestDataFactory.java
PetTestDataFactory.petPayload(name, status)  // POST /pet payload
PetTestDataFactory.randomPetPayload()        // random pet payload
PetTestDataFactory.randomPetName()           // "Buddy", "Max"...
PetTestDataFactory.randomPetStatus()         // "available"|"pending"|"sold"
PetTestDataFactory.orderPayload(petId)       // POST /store/order payload
PetTestDataFactory.userPayload()             // POST /user payload

// Insurance — api/insurance/InsuranceTestDataFactory.java
InsuranceTestDataFactory.standardQuoteRequest()
InsuranceTestDataFactory.teenDriverQuoteRequest()
InsuranceTestDataFactory.highRiskQuoteRequest()

// Healthcare — api/healthcare/FhirTestDataFactory.java (planned)
FhirTestDataFactory.patientPayload()
FhirTestDataFactory.claimPayload()
```

---

### `reporting/AllureHelper.java`

**Purpose:** Attaches test evidence to Allure report automatically.

**What gets attached without any test code:**
```
AllureRestAssured filter (in ApiClient) auto-attaches:
  → Full HTTP request (method, URL, headers, body)
  → Full HTTP response (status, headers, body)
  → Response time in milliseconds
```

**What tests explicitly attach:**
```java
AllureHelper.attachResponse("POST /pet", response);  // formatted
AllureHelper.parameter("Pet Name", "Buddy");          // test params
AllureHelper.step("Verify pet ID returned", () -> {  // named step
    // assertions
});
AllureHelper.description("Tests full CRUD for /pet");
AllureHelper.note("PetStore API returns 200 not 201 for POST");
```

**Result in Allure report:**
```
Each test shows:
  ✅ Test name + description
  ✅ @Epic / @Feature / @Story grouping
  ✅ Parameters (what data was used)
  ✅ Steps (what happened)
  ✅ Request attachment (what was sent)
  ✅ Response attachment (what came back)
  ✅ Duration + SLA result
```

---

### `ai/TestGenerator.java`

**Purpose:** Calls LLM API with OpenAPI spec, parses Java code blocks,
writes test files to disk.

**Flow:**
```
1. Receives OpenAPI spec as string
2. Builds structured prompt:
     "Generate TestNG tests using ApiClient,
      ResponseValidator, TestDataFactory..."
3. POSTs to LLM API (Anthropic Claude)
4. Parses response for ```java ... ``` blocks
5. Extracts class name from each block
6. Writes .java files to ai-generated/ directory
```

---

### `ai/TestGeneratorRunner.java`

**Purpose:** CLI entry point — detects spec source and delegates to TestGenerator.

```
No args    → fetches https://petstore.swagger.io/v2/swagger.json
Local path → reads file from filesystem
HTTP URL   → fetches from remote URL
```

---

## 4. Design Patterns

### Facade Pattern — `ApiClient`
```
Problem: RestAssured has complex setup (base URL, auth, timeouts,
         filters) that would be repeated in every test.
Solution: ApiClient hides all complexity behind 6 simple methods.
Benefit:  Tests contain zero RestAssured configuration code.
```

### Fluent Interface — `ResponseValidator`
```
Problem: Hamcrest assertions are verbose and don't read naturally.
Solution: Method chaining where every method returns `this`.
Benefit:  .statusCode(200).withinSla().hasField("id") reads like
          English — clear intent, easy to review in PRs.
```

### Factory Pattern — Two-Tier Design
```
Problem: Tests building raw Maps/POJOs inline creates duplication
         and breaks when schema changes.
Solution: Two-tier factory hierarchy:
  Tier 1 → shared/TestDataFactory     — generic data (ALL projects)
  Tier 2 → api/{capstone}/XxxTestDataFactory — domain data (ONE project)
Benefit:  Schema change → fix one factory → all tests fixed.
          shared/ stays clean — no industry-specific knowledge.

Design principle applied: Single Responsibility + Common Reuse
  TestDataFactory    → randomId, randomEmail, nonExistentId
  PetTestDataFactory → petPayload, orderPayload, userPayload
  InsuranceTestDataFactory → quoteRequest, policyRequest
  FhirTestDataFactory → patientPayload, claimPayload (planned)
```

### Singleton / Static Utility — `EnvConfig`, `BaseConfig`
```
Problem: Reading properties files on every test wastes I/O.
Solution: Static initializer loads config once at JVM startup.
Benefit:  Zero redundant I/O across 29+ tests.
```

### Template Method — TestNG lifecycle
```
Problem: Every test class needs consistent setup and cleanup.
Solution: @BeforeClass/@AfterClass define the contract;
          @Test methods fill in specific behavior.
Benefit:  Consistent lifecycle, alwaysRun=true ensures cleanup
          even when tests fail.
```

### Strategy Pattern — AI Generator
```
Problem: LLM provider may change (Claude → GPT → Ollama).
Solution: LLM_API_URL and LLM_MODEL are configurable via env vars.
Benefit:  Swap providers without changing a line of code.
```

### API Object Model
```
Problem: Page Object Model (POM) applies to UI — what about APIs?
Solution: Separate HTTP layer (ApiClient), assertion layer
          (ResponseValidator), data layer (models/), test layer
          (test classes).
Benefit:  Tests contain only domain logic — zero HTTP plumbing.
```

---

## 5. Test Execution Flow — Debug Walkthrough

### Phase 1 — Maven Build
```
mvn test -pl api -am

→ Reads root pom.xml
→ Resolves build order: shared → api
→ Compiles shared/src/main/java/ → shared.jar → .m2
→ Compiles api/src/main/java/    → model classes
→ Compiles api/src/test/java/    → test classes
→ Copies api/src/test/resources/ → target/test-classes/
```

### Phase 2 — JVM Startup + Static Initializers
```
JVM starts
→ EnvConfig static block fires:
    reads ENV_NAME → "default"
    loads config/default.properties
    logs: "EnvConfig initialised for environment: default"

→ BaseConfig resolves all constants:
    BASE_URL = "https://petstore.swagger.io/v2"
    REQUEST_TIMEOUT_MS = 5000

→ ApiClient static block fires:
    builds BASE_SPEC (one time only)
    logs: "ApiClient initialised — baseUri: https://..."
```

**🔍 Breakpoint here if:** BASE_URL is wrong or auth not injecting.

### Phase 3 — TestNG Reads testng.xml
```
→ Parses suite configuration
→ Discovers test classes: PetTests, StoreTests, UserTests
→ Reads parallel="classes", thread-count="3"
→ Plans execution: 3 parallel threads
→ Registers AllureTestNg listener
```

**🔍 Breakpoint here if:** "Cannot find class in classpath" error.

### Phase 4 — Parallel Execution Starts
```
Thread 1 → PetTests   (@BeforeClass → 10 @Tests → @AfterClass)
Thread 2 → StoreTests (@BeforeClass →  7 @Tests → @AfterClass)
Thread 3 → UserTests  (@BeforeClass → 12 @Tests → @AfterClass)
```

### Phase 5 — Single @Test Execution
```
Example: PetTests.createPet_happyPath()

1. PetTestDataFactory.petPayload("Buddy", "available")
     → generates random id, category, tags, photoUrls
     → uses TestDataFactory.randomId() internally
     → lives in api/petstore/ — NOT in shared/

2. AllureHelper.parameter("Pet Name", "Buddy")
     → written to allure-results/ as metadata

3. ApiClient.post("/pet", payload)
     → takes BASE_SPEC
     → serializes Map → JSON
     → AllureRestAssured filter captures request
     → HTTP POST to https://petstore.swagger.io/v2/pet
     → waits up to 5000ms
     → AllureRestAssured filter captures response
     → returns Response object

4. ResponseValidator.from(response)
     .statusCode(200)     → getStatusCode() == 200 ✅
     .withinSla()         → getTime() <= 5000ms ✅
     .hasField("id")      → jsonPath("id") != null ✅
     .fieldEquals("name") → jsonPath("name") == "Buddy" ✅

5. createdPetId = response.jsonPath().get("id")
     → stored for use in later tests
```

**🔍 Breakpoint here if:** Assertion fails — check allure-results/
attachment file for actual request/response before reading stack trace.

### Phase 6 — @AfterClass Cleanup
```
@AfterClass(alwaysRun = true)
→ alwaysRun=true means runs EVEN if tests failed
→ DELETE /pet/{createdPetId}
→ prevents orphaned test data accumulation
```

**🔍 Breakpoint here if:** Test data not being cleaned up.

### Phase 7 — Results Aggregation
```
All 3 threads complete
TestNG aggregates: 29 run, 0 failures, 0 errors, 0 skipped
Surefire writes:
  target/surefire-reports/TestSuite.xml
  target/surefire-reports/TestSuite.txt
Maven exit code: 0 (success) or 1 (failures)
```

### Phase 8 — Allure Report
```
allure serve api/target/allure-results

→ Reads *-result.json    (test metadata + status)
→ Reads *-container.json (suite/class groupings)
→ Reads *-attachment.*   (request/response bodies)
→ Groups by @Epic → @Feature → @Story
→ Builds timeline from timestamps
→ Spins up HTTP server
→ Opens browser
```

---

## 6. Configuration System

### Environment Variable Priority
```
Highest: System env vars      (CI/CD, export in terminal)
Middle:  ENV_NAME.properties  (environment-specific)
Lowest:  default.properties   (local development)
```

### Running Different Environments
```bash
# Local (uses default.properties)
mvn test -pl api -am

# Staging (uses staging.properties)
ENV_NAME=staging mvn test -pl api -am

# Override single value
BASE_URL=https://other-api.com mvn test -pl api -am

# CI/CD (GitHub Actions secrets override everything)
# Set in .github/workflows/ci.yml:
env:
  BASE_URL: ${{ vars.BASE_URL }}
  API_KEY:  ${{ secrets.API_KEY }}
```

### Config Hierarchy Diagram
```
CI Secret: BASE_URL=https://prod.api.com
    ↓ (wins if set)
export BASE_URL=https://local.api.com
    ↓ (wins if no env var)
config/staging.properties: BASE_URL=https://staging.api.com
    ↓ (wins if no env-specific file)
config/default.properties: BASE_URL=https://petstore.swagger.io/v2
```

---

## 7. AI Test Generation Pipeline

```
TestGeneratorRunner.main(args)
    │
    ├── args[0] starts with "http" → fetchFromUrl()
    │       → Java HttpClient GET
    │       → returns spec JSON string
    │
    ├── args[0] is local path → Files.readString()
    │       → reads from filesystem
    │
    └── no args → fetches PetStore default spec
            ↓
    TestGenerator.generateFromSpecString(spec, projectName)
            ↓
    buildPrompt(spec)
        → "Generate TestNG tests using ApiClient,
           ResponseValidator, TestDataFactory..."
            ↓
    callLlmApi(prompt)
        → POST https://api.anthropic.com/v1/messages
        → model: claude-sonnet-4-20250514
        → returns LLM response text
            ↓
    extractAndWriteJavaFiles(response, projectName)
        → splits on ```java markers
        → extracts class name from each block
        → writes to ai-generated/{projectName}/
            ↓
    Output:
        api/src/test/java/com/aitesting/api/
            aigenerated/petstore/
                PetTests.java       ← AI-written
                StoreTests.java     ← AI-written
                UserTests.java      ← AI-written
```

---

## 8. Reporting Pipeline

```
Test run completes
    ↓
AllureTestNg listener writes results:
    api/target/allure-results/
        {uuid}-result.json      ← one per test (pass/fail/status)
        {uuid}-container.json   ← one per class (grouping)
        {uuid}-attachment.txt   ← request/response bodies
        {uuid}-attachment.html  ← formatted HTML attachments
    ↓
allure serve api/target/allure-results
    ↓
Allure reads all files → builds report:
    Overview    → total counts, pass rate, duration
    Suites      → grouped by test class
    Behaviors   → grouped by @Epic/@Feature/@Story
    Timeline    → parallel execution visualization
    Packages    → grouped by Java package
    ↓
HTTP server starts → browser opens
```

---

## 9. CI/CD Pipeline

```
git push to main or develop
    ↓
GitHub Actions triggers ci.yml
    ↓
Job: build-and-test
    ├── actions/checkout@v4
    ├── actions/setup-java@v4  (Java 17, Temurin)
    ├── mvn install -pl shared -am -DskipTests
    ├── mvn test -pl api -am
    │       env vars injected from GitHub secrets
    ├── mvn allure:report -pl api
    ├── actions/upload-artifact (allure-results, 30 days)
    └── peaceiris/actions-gh-pages
            → publishes to GitHub Pages
            → live URL: njmarshall.github.io/ai-test-automation

Job: generate-tests (workflow_dispatch only)
    ├── builds shared
    ├── runs TestGeneratorRunner
    └── commits generated tests back to repo
```

---

## 10. Adding New Features to Shared

The shared library is designed for **incremental expansion**.
Adding a new feature never breaks existing tests.

### Planned Expansions

**`AsyncApiClient.java`** — for polling and webhook patterns:
```java
// Usage in tests:
AsyncApiClient.pollUntil(
    "/credit-applications/" + appId,
    "status", "approved",
    30, 2    // max 30s, poll every 2s
);
```

**`WireMockHelper.java`** — for mocking third-party APIs:
```java
// Start mock server, stub responses
WireMockHelper.stub("GET", "/external/credit", 200, mockResponse);
```

**`SchemaValidator.java`** — for JSON schema registry:
```java
// Validate against versioned schema
SchemaValidator.validate(response, "pet-schema-v2.json");
```

**`RetryHandler.java`** — for flaky external APIs:
```java
// Retry with exponential backoff
RetryHandler.withBackoff(() -> ApiClient.get("/flaky"), 3);
```

### Golden Rule for Shared Additions

```
✅ New class in shared/ → used by all capstones immediately
✅ Backwards compatible — never change existing method signatures
✅ Configurable via BaseConfig/EnvConfig — no hard-coded values
✅ Allure-aware — attach evidence automatically
❌ Never import from api/ into shared/ — one-way dependency only
```
