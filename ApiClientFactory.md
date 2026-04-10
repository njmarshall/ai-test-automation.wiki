# ApiClientFactory

> **SOLID — Interface Segregation Principle**
> Each test class gets exactly the client it needs.
> No test is forced to use a client configured for another server.

---

## Table of Contents

1. [Why ApiClientFactory Exists](#1-why-apiclientfactory-exists)
2. [The Problem It Solved](#2-the-problem-it-solved)
3. [Usage](#3-usage)
4. [Available Factory Methods](#4-available-factory-methods)
5. [Critical Setup Rule](#5-critical-setup-rule)
6. [Design Decisions](#6-design-decisions)
7. [Adding a New Server](#7-adding-a-new-server)

---

## 1. Why ApiClientFactory Exists

Before `ApiClientFactory`, `ApiClient` was a static class with
one `BASE_URL` locked at JVM startup. This worked fine for PetStore
but broke completely when Insurance tests needed to talk to WireMock
running on a different port.

The symptom: every Insurance test connected to `localhost:8080`
(RestAssured's default) instead of `localhost:8089` (WireMock).

The root cause: static `ApiClient` initializes `BASE_URL` once
at JVM startup from `BaseConfig.BASE_URL`. There was no way
to point different test classes at different servers.

The fix: `ApiClientFactory` — creates `ApiClient` instances per server.

---

## 2. The Problem It Solved

```
BEFORE (violation of Interface Segregation):
  Every Insurance test class duplicated 6 lines:

  private static RequestSpecification wireMockSpec;

  wireMockSpec = new RequestSpecBuilder()
      .setBaseUri(WireMockHelper.BASE_URL)
      .setContentType(ContentType.JSON)
      .setAccept(ContentType.JSON)
      .build();

  And every API call used:
  RestAssured.given().spec(wireMockSpec).post("/claims", payload)

AFTER (Interface Segregation):
  private static ApiClient api;

  api = ApiClientFactory.forWireMock();  // one line

  api.post("/claims", payload)           // clean
```

**Result:** 6 lines of duplicated setup → 1 line per test class.
Zero `RequestSpecification` or `RequestSpecBuilder` imports in tests.

---

## 3. Usage

```java
// In @BeforeClass — choose the right factory method:

// PetStore tests — primary API (BaseConfig.BASE_URL):
private static ApiClient api;

@BeforeClass
public void setup() {
    api = ApiClientFactory.forPrimaryApi();
}

// Insurance / Healthcare WireMock tests:
private static ApiClient api;

@BeforeClass
public void setup() {
    WireMockHelper.start();              // ← ALWAYS first!
    api = ApiClientFactory.forWireMock();
}

// Healthcare real FHIR server:
private static ApiClient api;

@BeforeClass
public void setup() {
    api = ApiClientFactory.forFhirApi();
}

// Custom URL (staging, other environments):
private static ApiClient api;

@BeforeClass
public void setup() {
    api = ApiClientFactory.forUrl("https://staging.myapi.com/v1");
}
```

**In test methods — identical regardless of server:**
```java
Response r = api.get("/Patient/TEST-12345678");
Response r = api.post("/claims", claimPayload);
Response r = api.patch("/policies/POL-123/cancel", "{}");
Response r = api.delete("/pet/482916");
```

---

## 4. Available Factory Methods

| Method | Server | Port | Use For |
|---|---|---|---|
| `forPrimaryApi()` | BaseConfig.BASE_URL | configured | PetStore, any main API |
| `forWireMock()` | localhost | 8089 | Insurance, Healthcare Claims, Payment |
| `forFhirApi()` | hapi.fhir.org/baseR4 | 443 | Healthcare Patient, Encounter |
| `forUrl(String)` | custom | custom | Staging, specific microservices |
| `forCreditBureau()` | CREDIT_API_URL env | 8089 default | Async credit checks (planned) |
| `forPaymentGateway()` | PAYMENT_API_URL env | 8089 default | Payment capstone (planned) |

---

## 5. Critical Setup Rule

**`WireMockHelper.start()` MUST be called BEFORE `ApiClientFactory.forWireMock()`.**

```java
// WRONG — api created before server starts:
@BeforeClass
public void setup() {
    api = ApiClientFactory.forWireMock();  // ← server not running!
    WireMockHelper.start();
}
// Result: all tests connect to localhost:8080 (RestAssured default)

// CORRECT — server starts first:
@BeforeClass
public void setup() {
    WireMockHelper.start();                // ← server up first ✅
    api = ApiClientFactory.forWireMock();  // ← now connects to 8089
}
```

This was a hard-won lesson — when the server is not running,
RestAssured silently falls back to `localhost:8080` instead of
throwing a clear error. Always start WireMock before creating
the client.

---

## 6. Design Decisions

### Why `private static ApiClient api`?

TestNG creates a new test class instance per `@Test` method.
Without `static`, `@BeforeClass` sets `api` on one instance
but all other instances have `api = null`.

```java
// WRONG — null for all instances except the first:
private ApiClient api;

// CORRECT — shared across all TestNG instances:
private static ApiClient api;
```

### Why instantiable ApiClient?

Java cannot have instance and static methods with the same name.
The original static `ApiClient.get()` etc. conflicted with
instance methods of the same signature.

Solution: ALL methods are instance methods. `ApiClient.DEFAULT`
is a static field pointing at a pre-built instance for backward
compatibility with PetStore tests.

```java
// PetStore backward compat (still works):
ApiClient.DEFAULT.get("/pet/1")

// New style via factory (preferred):
ApiClient api = ApiClientFactory.forPrimaryApi();
api.get("/pet/1")
```

### Why hardcode port 8089 instead of `WireMockHelper.PORT`?

`ApiClientFactory` lives in `shared/src/main/java`.
`WireMockHelper` lives in `api/src/test/java`.
`shared/` cannot import from `api/test/` — one-way dependency.

Port 8089 is defined as a constant in both:
- `WireMockHelper.PORT = 8089`
- `ApiClientFactory.forWireMock()` URL = `http://localhost:8089`

---

## 7. Adding a New Server

When a new capstone needs a different server, add one method:

```java
// In ApiClientFactory.java:

/**
 * Creates a client for the Payment Gateway API.
 * URL configured via PAYMENT_API_URL environment variable.
 */
public static ApiClient forPaymentGateway() {
    String url = System.getenv().getOrDefault(
        "PAYMENT_API_URL", "http://localhost:8089");
    log.debug("Creating ApiClient for Payment Gateway: {}", url);
    return new ApiClient(url);
}
```

Then in your test class:
```java
@BeforeClass
public void setup() {
    WireMockHelper.start();
    api = ApiClientFactory.forPaymentGateway();
}
```

Zero changes to existing tests. Zero changes to `ApiClient`.
Open/Closed Principle — open for extension, closed for modification.
