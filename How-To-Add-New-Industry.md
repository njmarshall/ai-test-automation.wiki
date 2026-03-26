# How to Add a New Industry Project

> This playbook lets any engineer add a new industry capstone
> to the framework in less than one day.
> Zero framework code changes required.

---

## The 6-Step Playbook

```
Step 1 → Research industry API (30 min)
Step 2 → Add domain models (1-2 hours)
Step 3 → Add test data factory (1-2 hours)
Step 4 → Add test classes (2-4 hours)
Step 5 → Register in testng.xml (5 min)
Step 6 → Configure environment (10 min)
Optional → Run AI generator (15 min)
```

---

## Step 1 — Research the Industry API

Before writing a single line of code, answer these questions:

```
1. Is there a public OpenAPI/Swagger spec?
   → YES: feed it to TestGeneratorRunner
   → NO: find API documentation and build models manually

2. What are the main resource endpoints?
   → List: POST /resource, GET /resource/{id}, etc.

3. What fields are required vs optional?
   → These drive your test data factory

4. What are the valid enum values?
   → status: "active" | "pending" | "cancelled"
   → These drive your @DataProvider tests

5. Are any calls asynchronous?
   → YES: plan for AsyncApiClient.pollUntil()
   → Identify: what triggers async? what is the terminal status?

6. Is there authentication?
   → API key / Bearer token / OAuth2?
   → Configure in BaseConfig + AuthHelper
```

---

## Step 2 — Add Domain Models

**Location:**
```
api/src/main/java/com/aitesting/api/models/YourIndustryModels.java
```

**Template:**
```java
package com.aitesting.api.models;

import com.fasterxml.jackson.annotation.JsonIgnoreProperties;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;
import java.util.List;

/**
 * YourIndustryModels groups all POJOs for the YourIndustry capstone.
 */
public class YourIndustryModels {

    // Main resource POJO
    @Data @Builder @NoArgsConstructor @AllArgsConstructor
    @JsonIgnoreProperties(ignoreUnknown = true)
    public static class MainResource {
        private String  id;
        private String  status;
        private String  name;
        // add all fields from API spec
    }

    // Request POJO
    @Data @Builder @NoArgsConstructor @AllArgsConstructor
    @JsonIgnoreProperties(ignoreUnknown = true)
    public static class CreateRequest {
        private String  name;
        private String  type;
        // add required and optional fields
    }

    // Nested types
    @Data @Builder @NoArgsConstructor @AllArgsConstructor
    @JsonIgnoreProperties(ignoreUnknown = true)
    public static class NestedObject {
        private String  field1;
        private Integer field2;
    }
}
```

**Naming convention:**
```
PetStore     → Pet.java, Order.java (simple, one class per resource)
Insurance    → InsuranceModels.java (grouped, domain is complex)
Healthcare   → FhirModels.java (grouped, many related resources)
Oil Industry → OilModels.java
```

---

## Step 3 — Add Test Data Factory

**Location:**
```
api/src/test/java/com/aitesting/api/yourindustry/
YourIndustryTestDataFactory.java
```

**Template:**
```java
package com.aitesting.api.yourindustry;

import com.aitesting.api.models.YourIndustryModels.*;
import com.aitesting.shared.dataprovider.TestDataFactory;
import com.github.javafaker.Faker;
import java.util.Random;

/**
 * YourIndustryTestDataFactory generates domain-specific test data.
 * Extends the shared TestDataFactory concept with industry specifics.
 */
public final class YourIndustryTestDataFactory {

    private static final Faker  faker  = new Faker();
    private static final Random random = new Random();

    // ── Happy path data ───────────────────────────────────────────

    /** Standard request — should succeed with 200/201. */
    public static CreateRequest standardRequest() {
        return CreateRequest.builder()
            .name(faker.company().name())
            .type("standard")
            // fill all required fields
            .build();
    }

    // ── Boundary data ─────────────────────────────────────────────

    /** Minimum valid values — lower boundary test. */
    public static CreateRequest minimumValuesRequest() { ... }

    /** Maximum valid values — upper boundary test. */
    public static CreateRequest maximumValuesRequest() { ... }

    // ── Negative data ─────────────────────────────────────────────

    /** Missing required field — expect 400. */
    public static CreateRequest missingRequiredFieldRequest() {
        return CreateRequest.builder()
            .name(null)   // intentionally null
            .type("standard")
            .build();
    }

    /** Invalid enum value — expect 400. */
    public static CreateRequest invalidTypeRequest() {
        return CreateRequest.builder()
            .name(faker.company().name())
            .type("not_a_valid_type")   // invalid enum
            .build();
    }

    private YourIndustryTestDataFactory() {}
}
```

**What to always include:**
```
✅ Standard / happy path scenario
✅ At least 2 boundary value scenarios (min + max)
✅ Missing required field scenario
✅ Invalid enum value scenario
✅ Non-existent ID for GET/DELETE tests
✅ Domain-specific edge cases (industry knowledge)
```

---

## Step 4 — Add Test Classes

**Location:**
```
api/src/test/java/com/aitesting/api/yourindustry/
├── YourResourceTests.java
└── YourIndustryTestDataFactory.java
```

**Template — complete test class:**
```java
package com.aitesting.api.yourindustry;

import com.aitesting.shared.assertions.ResponseValidator;
import com.aitesting.shared.http.ApiClient;
import com.aitesting.shared.reporting.AllureHelper;
import io.qameta.allure.*;
import io.restassured.response.Response;
import org.testng.annotations.*;

@Epic("Your Industry API")
@Feature("Main Resource Endpoint")
public class YourResourceTests {

    private String createdResourceId;

    @BeforeClass(alwaysRun = true)
    public void suiteSetup() {
        AllureHelper.description("Full CRUD for /resource endpoint");
    }

    @AfterClass(alwaysRun = true)
    public void suiteTeardown() {
        if (createdResourceId != null) {
            ApiClient.delete("/resource/" + createdResourceId);
        }
    }

    // ── POST /resource ────────────────────────────────────────────

    @Test(priority = 1)
    @Story("Create Resource")
    @Severity(SeverityLevel.BLOCKER)
    @Description("POST /resource with valid payload returns 201.")
    public void createResource_happyPath() {
        var payload = YourIndustryTestDataFactory.standardRequest();
        AllureHelper.parameter("Name", payload.getName());

        Response response = ApiClient.post("/resource", payload);
        AllureHelper.attachResponse("POST /resource", response);

        ResponseValidator.from(response)
            .statusCode(201)
            .withinSla()
            .hasField("id")
            .hasField("status");

        createdResourceId = response.jsonPath().getString("id");
    }

    // ── GET /resource/{id} ────────────────────────────────────────

    @Test(priority = 2, dependsOnMethods = "createResource_happyPath")
    @Story("Get Resource")
    @Severity(SeverityLevel.BLOCKER)
    @Description("GET /resource/{id} for existing resource returns 200.")
    public void getResource_found() {
        Response response = ApiClient.get("/resource/" + createdResourceId);
        AllureHelper.attachResponse("GET /resource", response);

        ResponseValidator.from(response)
            .statusCode(200)
            .withinSla()
            .hasField("id")
            .fieldEquals("id", createdResourceId);
    }

    @Test(priority = 3)
    @Story("Get Resource")
    @Severity(SeverityLevel.CRITICAL)
    @Description("GET /resource/{id} for non-existent ID returns 404.")
    public void getResource_notFound() {
        Response response = ApiClient.get("/resource/DOES-NOT-EXIST");
        AllureHelper.attachResponse("GET /resource (not found)", response);

        ResponseValidator.from(response).statusCode(404);
    }

    // ── Negative tests ────────────────────────────────────────────

    @Test(priority = 10)
    @Story("Create Resource - Validation")
    @Severity(SeverityLevel.CRITICAL)
    @Description("POST /resource missing required field returns 400.")
    public void createResource_missingField_badRequest() {
        var payload =
            YourIndustryTestDataFactory.missingRequiredFieldRequest();

        Response response = ApiClient.post("/resource", payload);
        AllureHelper.attachResponse("POST /resource (missing field)", response);

        ResponseValidator.from(response).statusCode(400);
    }

    // ── Data-driven tests ─────────────────────────────────────────

    @Test(dataProvider = "validTypes")
    @Story("Create Resource - Types")
    @Severity(SeverityLevel.NORMAL)
    @Description("All valid type values should return 201.")
    public void createResource_validTypes(String type) {
        AllureHelper.parameter("Type", type);
        // test implementation
    }

    @DataProvider(name = "validTypes")
    public Object[][] validTypes() {
        return new Object[][] {
            { "type_a" },
            { "type_b" },
            { "type_c" }
        };
    }
}
```

**Test coverage checklist — every new class should have:**
```
✅ POST happy path (201)
✅ GET found (200)
✅ GET not found (404)
✅ PUT/PATCH update (200)
✅ DELETE happy path (200)
✅ DELETE not found (404)
✅ POST missing required field (400)
✅ POST invalid enum value (400)
✅ @DataProvider for all valid enum values
✅ Boundary value tests (min/max numeric fields)
✅ @AfterClass cleanup with alwaysRun=true
```

---

## Step 5 — Register in testng.xml

Open `api/src/test/resources/testng.xml` and add:

```xml
<test name="Your Industry Tests">
    <classes>
        <class name="com.aitesting.api.yourindustry.YourResourceTests"/>
        <!-- add more classes as you build them -->
    </classes>
</test>
```

**Important:** Add inside the `<suite>` tag, after existing `<test>` blocks.

---

## Step 6 — Configure Environment

**Option A — Use default.properties (local dev):**
```properties
# api/src/test/resources/config/default.properties
BASE_URL=https://your-industry-api.com/v1
API_KEY=your_api_key
RESPONSE_TIME_SLA_MS=5000
```

**Option B — Create industry-specific properties:**
```properties
# api/src/test/resources/config/yourindustry.properties
BASE_URL=https://your-industry-api.com/v1
API_KEY=your_api_key
RESPONSE_TIME_SLA_MS=8000
```

Run with:
```bash
ENV_NAME=yourindustry mvn test -pl api -am
```

**Option C — Override via environment variable:**
```bash
BASE_URL=https://your-api.com mvn test -pl api -am
```

---

## Optional — Run AI Test Generator

If the industry has a public OpenAPI spec:

```bash
export LLM_API_KEY=your_anthropic_key

# From URL
mvn exec:java -pl shared \
  -Dexec.mainClass="com.aitesting.shared.ai.TestGeneratorRunner" \
  -Dexec.args="https://your-api.com/openapi.json yourindustry"

# From local file
mvn exec:java -pl shared \
  -Dexec.mainClass="com.aitesting.shared.ai.TestGeneratorRunner" \
  -Dexec.args="api/src/test/resources/your-api-spec.json yourindustry"
```

Generated tests appear in:
```
api/src/test/java/com/aitesting/api/aigenerated/yourindustry/
```

Review generated tests, move good ones to your main package,
discard any that don't make sense for the domain.

---

## What the Shared Framework Provides Automatically

Once your models, factory and test classes are in place,
the shared framework handles everything else:

| Shared Component | What it does for your new project |
|---|---|
| `ApiClient` | Base URL, auth, timeouts, Allure filter — zero config |
| `ResponseValidator` | All assertions — status, SLA, JSON fields, schema |
| `TestDataFactory` | Random IDs, emails, names, strings |
| `AllureHelper` | Request/response attached to every test automatically |
| `EnvConfig` | Loads correct properties for your environment |
| `BaseConfig` | Applies SLA, timeout, retry settings |
| `testng.xml` | Runs your suite in parallel with all other suites |
| `ci.yml` | GitHub Actions picks up your tests automatically |

**You write:** domain models + test data + test logic
**Framework handles:** everything else

---

## Estimated Time Per Industry

| Task | Time |
|---|---|
| Research API + terminology | 30-60 min |
| Domain models | 1-2 hours |
| Test data factory | 1-2 hours |
| Test classes (basic CRUD) | 2-3 hours |
| Register + configure | 15 min |
| Run + fix issues | 30-60 min |
| **Total** | **~1 day** |

With AI generator: subtract 2-3 hours from test classes.

---

## Real Example — Adding Oil Industry

```
Step 1: Research
  → Find OpenAPI spec at https://oilapi.example.com/swagger.json
  → Key resources: Drill, Pipeline, WellLog, ProductionReport
  → Async: drill approval, inspection scheduling

Step 2: Models → OilModels.java
  → OilDrill {id, wellName, depth, status, location}
  → OilPipeline {id, length, diameter, pressureRating}
  → DrillRequest {wellName, targetDepth, location, operatorId}

Step 3: Factory → OilTestDataFactory.java
  → standardDrillRequest() → depth 5000ft, land-based
  → offshoreRillRequest()  → depth 15000ft, offshore
  → invalidDepthRequest()  → depth -100ft (negative)

Step 4: Tests → OilDrillTests.java
  → createDrill_onshore_happyPath()
  → createDrill_offshore_deepWater()
  → getDrill_found(), getDrill_notFound()
  → createDrill_invalidDepth_returns422()

Step 5: testng.xml
  → <class name="com.aitesting.api.oilindustry.OilDrillTests"/>

Step 6: config/oilindustry.properties
  → BASE_URL=https://oilapi.example.com/v1
```
