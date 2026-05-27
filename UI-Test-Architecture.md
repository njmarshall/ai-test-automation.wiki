# UI Test Architecture — Roadmap

> **Current state (Option A):** UI utilities live in `api/src/test/java/com/aitesting/ui/`
> **Future state (Option B):** Dedicated `ui-shared/` Maven module when 3+ UI suites exist (counted by site).

---

## Why This Decision Was Made

Playwright is a test-scoped dependency (`<scope>test</scope>`).
Maven's `shared/` module compiles to a production jar — it cannot
import test-scoped libraries. This is the same reason
`WireMockHelper` lives in `api/src/test/` not `shared/`.

```
Same rule, applied consistently:
  WireMockHelper  → api/src/test/java/com/aitesting/util/api/
  PlaywrightFactory → api/src/test/java/com/aitesting/ui/
  BasePage          → api/src/test/java/com/aitesting/ui/
  UIConfig          → api/src/test/java/com/aitesting/ui/
  ScreenshotHelper  → api/src/test/java/com/aitesting/ui/
```

Since ALL UI capstones live in the same `api/` module,
they all share `com.aitesting.ui.*` with zero duplication.

---

## Current Structure (Option A — 2 UI suites)

Two sites, each tested with both Selenium and Playwright:

```
api/src/test/java/com/aitesting/
  ui/                          ← shared Playwright utilities
    UIConfig.java              ← browser settings
    PlaywrightFactory.java     ← browser lifecycle (per thread)
    BasePage.java              ← common page actions
    ScreenshotHelper.java      ← failure screenshots
    selenium/                  ← shared Selenium utilities
      DriverFactory.java       ← WebDriver lifecycle (per thread)
      SeleniumBasePage.java    ← common page actions
      SeleniumScreenshotHelper.java ← failure screenshots

  petstore/ui/                 ← PetStore Swagger UI tests
    PetStoreUITests.java       ← Playwright
    PetStoreSeleniumTests.java ← Selenium
  petstore/pom/                ← Playwright Page Objects
    SwaggerHomePage.java
    PetEndpointPage.java
  petstore/selenium/pages/     ← Selenium Page Objects
    SwaggerHomePageSelenium.java
    PetEndpointPageSelenium.java

  saucedemo/SauceDemo.java     ← site constants
  saucedemo/ui/                ← SauceDemo end-to-end tests
    SauceDemoPlaywrightTests.java
    SauceDemoSeleniumTests.java
  saucedemo/playwright/pages/  ← Playwright Page Objects (login, inventory, cart, checkout)
  saucedemo/selenium/pages/    ← Selenium Page Objects (same pages)
```

### How it runs

- **Selenium and Playwright:** the same scenarios are written in both tools.
  Selenium (`selenium-java`) and Playwright are both test-scoped in `api/pom.xml`.
  SauceDemo suite added in [#26](https://github.com/njmarshall/ai-test-automation/pull/26).
- **Per-thread factories:** `PlaywrightFactory` and `DriverFactory` keep their
  browser objects in `ThreadLocal`s, so Surefire's `parallel=classes` runs never
  share a browser ([#28](https://github.com/njmarshall/ai-test-automation/pull/28)).
- **Non-blocking UI E2E job:** every browser test is in TestNG group `ui-live`,
  which the gate excludes. The CI job `ui-e2e` (`.github/workflows/ci.yml`) runs it
  headless with `-Dgroups=ui-live -DexcludedGroups= -DthreadCount=4`, so all four
  classes start at once, and with `continue-on-error: true`, so an outage on
  either public site never fails the build ([#28](https://github.com/njmarshall/ai-test-automation/pull/28)).
- **Waits:** pages wait for the page load event plus a visible element
  (`waitForVisible(...)`), not for network idle, which some sites (saucedemo.com)
  never reach ([#29](https://github.com/njmarshall/ai-test-automation/pull/29), [#30](https://github.com/njmarshall/ai-test-automation/pull/30)).

---

## Future Structure (Option B — 3+ UI suites)

If the UI suite count reaches 3, refactor to dedicated Maven modules.
Insurance, Healthcare and Payment UI are **possible future suites**; none exist today.

```
ai-test-automation/
  pom.xml              ← add ui-shared and ui to modules list
  shared/              ← API utilities (unchanged)
  ui-shared/           ← NEW: UI utilities module
    pom.xml            ← depends on Playwright and Selenium (compile scope)
    src/main/java/com/aitesting/shared/ui/
      UIConfig.java
      PlaywrightFactory.java
      BasePage.java
      ScreenshotHelper.java
      selenium/
        DriverFactory.java
        SeleniumBasePage.java
        SeleniumScreenshotHelper.java
  api/                 ← API tests (unchanged)
  ui/                  ← NEW: all UI tests module
    pom.xml            ← depends on ui-shared/
    src/test/java/com/aitesting/
      petstore/        ← PetStore Swagger UI tests + Page Objects (moved)
      saucedemo/       ← SauceDemo tests + Page Objects (moved)
      insurance/ui/    ← possible future suite
      healthcare/ui/   ← possible future suite
      payment/ui/      ← possible future suite
```

### Root pom.xml change

```xml
<modules>
    <module>shared</module>
    <module>ui-shared</module>   <!-- ADD -->
    <module>api</module>
    <module>ui</module>          <!-- ADD -->
</modules>
```

### ui-shared/pom.xml

```xml
<dependency>
    <groupId>com.microsoft.playwright</groupId>
    <artifactId>playwright</artifactId>
    <!-- use the Playwright version in api/pom.xml -->
    <!-- compile scope — allowed in dedicated ui module -->
</dependency>
```

(Selenium moves the same way: `selenium-java`, at the version in `api/pom.xml`.)

### ui/pom.xml

```xml
<dependency>
    <groupId>com.aitesting</groupId>
    <artifactId>ui-shared</artifactId>
    <version>${project.version}</version>
    <scope>test</scope>
</dependency>
```

---

## When to Trigger the Refactor

```
Rule:    count UI suites by site, not by test class or tool
         (PetStore in Selenium + Playwright = 1 suite)

Current count: 2 (PetStore Swagger UI, SauceDemo)
Trigger at:    3 or more

Estimated effort: 2-3 hours
Risk: Medium (Maven multi-module changes)
```
