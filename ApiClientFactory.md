# ApiClientFactory

> **Design — Static Factory Methods**
> One static method per target server (`forPrimaryApi()`, `forWireMock(port)`, `forFhirApi()`),
> each returning a configured `ApiClient` for that server.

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
BEFORE: every Insurance test class built its own WireMock RequestSpecification (6 duplicated lines)

  private static RequestSpecification wireMockSpec;

  wireMockSpec = new RequestSpecBuilder()
      .setBaseUri(WireMockHelper.BASE_URL)
      .setContentType(ContentType.JSON)
      .setAccept(ContentType.JSON)
      .build();

  And every API call used:
  RestAssured.given().spec(wireMockSpec).post("/claims", payload)

AFTER: static factory methods
  private static ApiClient api;

  api = ApiClientFactory.forWireMock();  // one line

  api.post("/claims", payload)           // clean
```

Since PR #27, forWireMock takes the port of the class's own WireMock server.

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

// Insurance / Healthcare WireMock tests — one WireMock server per class:
private WireMockHelper wireMock;
private ApiClient api;

@BeforeClass(alwaysRun = true)
public void suiteSetup() {
    wireMock = WireMockHelper.startFor(getClass());   // own server, free port
    api = ApiClientFactory.forWireMock(wireMock.port());
}

@AfterClass(alwaysRun = true)
public void suiteTeardown() {
    if (wireMock != null) wireMock.stop();
}

@BeforeMethod(alwaysRun = true)
public void resetStubs() {
    wireMock.reset();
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
| `forWireMock(int port)` | localhost | the class's own WireMock port (free port chosen at start) | Insurance, Healthcare Claims, Prior Auth |
| `forFhirApi()` | hapi.fhir.org/baseR4 | 443 | Healthcare Patient, Encounter |
| `forUrl(String)` | custom | custom | Staging, specific microservices |
| `forCreditBureau()` | CREDIT_API_URL env | 8089 default | Async credit checks (planned) |
| `forPaymentGateway()` | PAYMENT_API_URL env | 8089 default | Payment capstone (planned) |

---

## 5. Critical Setup Rule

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

## 6. Design Decisions

### Does `api` need to be `static`?

No. TestNG creates one instance of each test class by default and runs all
of that class's `@Test` methods on it, so a field set in `@BeforeClass` is
visible to every test in the class. (JUnit 5 is the one that creates a new
instance per test method by default.)

Since PR #27, the WireMock test classes use instance fields, because each
class owns its own WireMock server:

```java
private WireMockHelper wireMock;
private ApiClient api;
```

Some examples in §3 still use `private static ApiClient api;`. That works
too, but it is not required.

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

### Why was the fixed port 8089 removed?

`WireMockHelper` used to be one static server on fixed port 8089, shared by
all five WireMock test classes, and the old no-arg `forWireMock()` hard-coded
`http://localhost:8089` to match.

That made parallel test classes clash: they all tried to bind port 8089 and
could reset or stop each other's server. In the PR #27 control run (old
static helper, `parallel=classes`) this caused 16 `Failed to bind to
/0.0.0.0:8089` errors.

Since PR #27, each class starts its own server on a free port and passes
that port to `ApiClientFactory.forWireMock(int port)`. There is
deliberately no no-arg `forWireMock()` any more.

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
