# AsyncApiClient

> **Async API patterns for healthcare, insurance and fintech.**
> Poll until approved. Wait for the decision. Handle the timeout.

---

## Table of Contents

1. [Why Async APIs Exist](#1-why-async-apis-exist)
2. [Three Polling Methods](#2-three-polling-methods)
3. [Usage Examples](#3-usage-examples)
4. [WireMock Polling Scenarios](#4-wiremock-polling-scenarios)
5. [Timeout and Backoff Strategy](#5-timeout-and-backoff-strategy)
6. [Industry Use Cases](#6-industry-use-cases)
7. [Common Mistakes](#7-common-mistakes)

---

## 1. Why Async APIs Exist

Many enterprise APIs cannot respond immediately — the work takes
seconds, minutes, or hours. Forcing the client to wait would
block connections and time out.

Instead they use async patterns:

```
Client: POST /prior-auth-requests
Server: 202 Accepted + {requestId: "PA-123"}
         ← immediately, work happens in background

Client: GET /prior-auth-requests/PA-123
Server: {status: "queued"}    ← not done yet
         ... wait ...

Client: GET /prior-auth-requests/PA-123
Server: {status: "approved"}  ← done!
```

The client polls the status endpoint until a terminal state arrives.
`AsyncApiClient` handles this pattern so test classes stay clean.

---

## 2. Three Polling Methods

### `pollUntil()` — wait for one specific status

```java
Response result = AsyncApiClient.pollUntil(
    api,              // ApiClient instance
    "/claims/CLM-123", // endpoint to poll
    "status",         // JSON field to check
    "approved",       // value to wait for
    60,               // timeout in seconds
    2                 // interval in seconds
);
```

Use when: you know exactly what status means "done"
(e.g. "approved", "complete", "active").

---

### `pollUntilTerminal()` — wait for any of several statuses

```java
Response result = AsyncApiClient.pollUntilTerminal(
    api,
    "/prior-auth/PA-123",
    "status",
    List.of("approved", "denied", "pended"), // any of these
    120,  // 2 minute timeout
    5     // poll every 5 seconds
);

// Then check which terminal state was reached:
String finalStatus = result.jsonPath().getString("status");
```

Use when: multiple outcomes are acceptable
(e.g. insurance decisions: approved OR denied OR referred).

---

### `pollWithBackoff()` — exponential backoff

```java
Response result = AsyncApiClient.pollWithBackoff(
    api,
    "/underwriting/UW-456",
    "status",
    "complete",
    300,  // 5 minute total timeout
    2,    // start polling every 2 seconds
    30    // cap at 30 seconds between polls
);
// Polls at: 2s, 4s, 8s, 16s, 30s, 30s, 30s...
```

Use when: the operation may take a long time and you want
to be respectful of the server (don't hammer it every second
for a 5-minute process).

---

## 3. Usage Examples

### Healthcare — Prior Authorization

```java
// Submit prior auth request
Response submitResp = api.post("/Claim",
    FhirTestDataFactory.electiveMriPriorAuth(patientId));
String priorAuthId = submitResp.jsonPath().getString("id");

// Poll until payer makes decision
Response decision = AsyncApiClient.pollUntilTerminal(
    api,
    "/Claim/" + priorAuthId,
    "status",
    List.of("approved", "denied", "pended"),
    300,  // prior auth can take up to 5 minutes
    10    // poll every 10 seconds
);

// Assert based on outcome
HealthResponseValidator.from(decision)
    .statusCode(200)
    .hasValidPriorAuthStatus();
```

---

### Insurance — Claims Adjudication

```java
// Submit claim
Response claimResp = api.post("/claims", claimPayload);
String claimId = claimResp.jsonPath().getString("claimId");

// Poll until adjudicated
Response adjudicated = AsyncApiClient.pollUntil(
    api,
    "/claims/" + claimId,
    "status",
    "approved",
    120,  // 2 minute timeout
    5     // poll every 5 seconds
);

InsuranceResponseValidator.from(adjudicated)
    .statusCode(200)
    .claimAmountIsPositive();
```

---

### Insurance — Credit Check (Third Party)

```java
// Submit credit check request
Response submitResp = api.post("/credit-checks",
    Map.of("applicantId", applicantId));
String jobId = submitResp.jsonPath().getString("jobId");

// Poll with backoff — credit checks typically 5-15 seconds
Response creditResult = AsyncApiClient.pollWithBackoff(
    api,
    "/jobs/" + jobId,
    "status",
    "complete",
    60,   // 1 minute max
    1,    // start at 1 second
    10    // cap at 10 seconds
);
```

---

## 4. WireMock Polling Scenarios

`AsyncApiClient` pairs with `WireMockHelper.stubPolling()` for
deterministic test scenarios:

```java
// Stub: 2 "processing" responses, then "approved"
WireMockHelper.stubPolling(
    "/prior-auth/PA-123",
    """{"status": "queued"}""",    // processing body
    """{"status": "approved"}""",  // final body
    2                               // number of processing responses
);

// Test polls → gets queued → queued → approved
Response result = AsyncApiClient.pollUntil(
    api, "/prior-auth/PA-123", "status", "approved", 30, 1
);
```

**How the scenario works:**
```
Poll 1: WireMock returns "queued"   (processing step 1)
Poll 2: WireMock returns "queued"   (processing step 2)
Poll 3: WireMock returns "approved" (final state)
AsyncApiClient returns Poll 3 response
```

---

## 5. Timeout and Backoff Strategy

### Choosing the right timeout

| API Type | Typical Response Time | Recommended Timeout |
|---|---|---|
| Synchronous API | < 3 seconds | Use `withinSla()` |
| Quick async (fraud check) | 2-10 seconds | 30 seconds |
| Medium async (credit check) | 5-30 seconds | 60 seconds |
| Slow async (prior auth) | 1-5 minutes | 300 seconds |
| Very slow (underwriting) | Hours | Use scheduled job |

### Choosing the right interval

```
Too short (poll every 100ms):
  → Hammers the server
  → Rate limiting risk
  → Wasteful

Too long (poll every 60s):
  → Tests run slowly
  → Hard to detect failures quickly

Rule of thumb:
  interval = max(1, expectedTime / 10)

  If expected: 10s → poll every 1s
  If expected: 60s → poll every 6s
  If expected: 300s → poll every 30s
```

---

## 6. Industry Use Cases

### Healthcare
```
Prior Authorization:      pollUntilTerminal → approved|denied|pended
Lab Results:              pollUntil → final
Radiology Report:         pollUntil → complete
Claims Adjudication:      pollUntil → approved|denied
Eligibility Verification: pollUntil → complete
```

### Insurance
```
MVR (Motor Vehicle Record): pollUntil → complete (2-10s)
Credit Check:               pollWithBackoff → complete (5-30s)
Fraud Screening:            pollUntil → complete (1-5s)
Claims Adjudication:        pollUntilTerminal → approved|denied (hours)
Underwriting Decision:      pollWithBackoff → approved|referred (minutes)
```

### Fintech
```
ACH Bank Transfer:          pollUntil → settled (1-2 days!)
Payment Processing:         pollUntil → captured (seconds)
KYC Verification:           pollUntilTerminal → approved|rejected
Card Authorization:         pollUntil → authorized (milliseconds)
```

---

## 7. Common Mistakes

### Mistake 1 — Timeout too short for real APIs

```java
// WRONG for prior auth (can take minutes):
AsyncApiClient.pollUntil(api, path, "status", "approved", 5, 1);

// CORRECT:
AsyncApiClient.pollUntil(api, path, "status", "approved", 300, 10);
```

### Mistake 2 — Not checking terminal failure

```java
// WRONG — loops forever if status goes to "denied":
AsyncApiClient.pollUntil(api, path, "status", "approved", 300, 5);

// CORRECT — use pollUntilTerminal to catch all outcomes:
AsyncApiClient.pollUntilTerminal(api, path, "status",
    List.of("approved", "denied", "pended"), 300, 5);
```

### Mistake 3 — Polling against real server without WireMock

```java
// Real async APIs take minutes — tests become slow and flaky.
// Use WireMockHelper.stubPolling() for fast deterministic tests.
// Only use real servers for integration/smoke tests.
```

### Mistake 4 — Wrong interval for WireMock tests

```java
// WireMock responds instantly — no need to wait between polls.
// Use interval=1 for WireMock tests.
AsyncApiClient.pollUntil(api, path, "status", "approved", 30, 1);
//                                                            ↑
//                                                1 second for WireMock
```
