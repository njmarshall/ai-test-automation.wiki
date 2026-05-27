# AI Test Automation — Wiki

Welcome to the knowledge base for the `ai-test-automation` framework.

---

## Framework Status

| Metric | Value |
|---|---|
| **Total tests** | 87 passing, 0 failures |
| **Industry capstones** | PetStore · Insurance · Healthcare |
| **Shared library** | ApiClient · ApiClientFactory · AsyncApiClient · CRTP hierarchy |
| **CI/CD** | GitHub Actions → Allure report on every push |

---

## Wiki Pages

| Page | Description |
|---|---|
| [Framework Architecture](Framework-Architecture) | Design patterns, component breakdown, debug walkthrough |
| [ApiClientFactory](ApiClientFactory) | Static factory methods — one configured client per server, WireMock integration |
| [AsyncApiClient](AsyncApiClient) | Polling, terminal state, exponential backoff patterns |
| [Alternative Design Patterns](Alternative-Design-Patterns) | CRTP implementation, ResponseValidator hierarchy |
| [Healthcare Industry Guide](Healthcare-Industry) | FHIR R4, HIPAA, async prior auth, 30 tests |
| [Insurance Industry Guide](Insurance-Industry) | Quote, policy, claims, async MVR, 28 tests |
| [UI Test Architecture](UI-Test-Architecture) | Selenium + Playwright layout, per-thread factories, non-blocking UI job, ui-shared/ roadmap |
| [How to Add a New Industry](How-To-Add-New-Industry) | Step-by-step playbook for any new capstone |
| [IntelliJ Setup and Debugging](IntelliJ-Setup-and-Debugging) | Open project, run tests, debug walkthrough |
| [Interview Preparation](Interview-Preparation) | AI test automation Q&A, design patterns |

---

## Quick Navigation

**I want to run the tests:**
→ See [README Quick Start](../README#quick-start)

**I want to understand ApiClientFactory:**
→ See [ApiClientFactory](ApiClientFactory)

**I want to add async polling to a test:**
→ See [AsyncApiClient](AsyncApiClient)

**I want to add a new industry capstone:**
→ See [How to Add a New Industry](How-To-Add-New-Industry)

**I want to understand CRTP:**
→ See [Alternative Design Patterns](Alternative-Design-Patterns)

**I am a hiring manager:**
→ See [README Project Highlights](../README#project-highlights)

---

## Architecture Evolution

```
Phase 1 — Foundation (PetStore):
  Static ApiClient → TestDataFactory → ResponseValidator
  TestNG + RestAssured + Allure + GitHub Actions

Phase 2 — Industry Capstones (Insurance):
  WireMockHelper → InsuranceTestDataFactory (CRTP)
  InsuranceResponseValidator (CRTP) → async polling

Phase 3 — Multi-Server + FHIR (Healthcare):
  ApiClientFactory (Static factory methods) → ApiClient instantiable
  AsyncApiClient (pollUntil / pollUntilTerminal / pollWithBackoff)
  FhirModels → FhirTestDataFactory (CRTP)
  HealthResponseValidator (CRTP)
  Real HAPI FHIR server + WireMock hybrid approach
```
