# IntelliJ IDEA — Setup, Running Tests and Debugging

> **Philosophy:**
> The best way to deeply understand any framework is to
> run it in debug mode and step through every line.
> This is how masters are made — from Turbo C debugger
> to Microsoft Studio to IntelliJ IDEA.
> The tools change. The discipline never does.

---

## Table of Contents

1. [Opening the Project in IntelliJ](#1-opening-the-project-in-intellij)
2. [Project Structure in IntelliJ](#2-project-structure-in-intellij)
3. [Running Tests from IntelliJ](#3-running-tests-from-intellij)
4. [Setting Up the Debugger](#4-setting-up-the-debugger)
5. [Essential Breakpoint Locations](#5-essential-breakpoint-locations)
6. [Step-by-Step Debug Walkthrough](#6-step-by-step-debug-walkthrough)
7. [IntelliJ Debug Windows Explained](#7-intellij-debug-windows-explained)
8. [Debugging Common Failures](#8-debugging-common-failures)
9. [IntelliJ Shortcuts Cheat Sheet](#9-intellij-shortcuts-cheat-sheet)
10. [Environment Variables in IntelliJ](#10-environment-variables-in-intellij)

---

## 1. Opening the Project in IntelliJ

### Step 1 — Open IntelliJ IDEA

```
Launch IntelliJ IDEA
→ Click "Open" (NOT "New Project")
→ Navigate to:
   ~/global/claude/ai-test-automation
→ Click "Open"
→ IntelliJ detects pom.xml automatically
→ Click "Open as Maven Project" when prompted
```

### Step 2 — Wait for Indexing

```
Bottom status bar shows:
  "Indexing..." → wait for this to complete
  "Resolving Maven dependencies..." → wait

This takes 1-3 minutes on first open.
IntelliJ downloads all dependencies to ~/.m2/
```

### Step 3 — Verify Maven Structure

```
Left panel → Project view should show:
  ai-test-automation
  ├── shared
  │   └── src/main/java/com/aitesting/shared/
  │       ├── ai/
  │       ├── assertions/
  │       ├── config/
  │       ├── dataprovider/
  │       ├── http/
  │       └── reporting/
  └── api
      └── src/
          ├── main/java/com/aitesting/api/models/
          └── test/java/com/aitesting/api/
              ├── petstore/
              └── insurance/
```

### Step 4 — Verify Maven is Configured

```
Right side panel → Maven icon (elephant 🐘)
→ Click it → should show:
   ai-test-automation
   ├── shared
   └── api

If not showing:
→ Right-click pom.xml (root)
→ "Add as Maven Project"
```

---

## 2. Project Structure in IntelliJ

### Understanding Source Roots

IntelliJ color-codes folders:

```
Blue folder   = Source root (src/main/java)
Green folder  = Test source root (src/test/java)
Yellow folder = Resource root (src/main/resources)
Purple folder = Test resource root (src/test/resources)

If colors are wrong:
→ Right-click folder
→ "Mark Directory As"
→ Select correct type
```

### Verifying Correct Setup

```
api/src/main/java    → should be BLUE
api/src/test/java    → should be GREEN
api/src/test/resources → should be PURPLE

shared/src/main/java → should be BLUE
```

---

## 3. Running Tests from IntelliJ

### Method 1 — Run Single Test Method

```
1. Open PetTests.java
2. Find createPet_happyPath() method
3. Click green ▶ arrow in left gutter
   (next to line number)
4. Select "Run createPet_happyPath()"

Result: only that one test runs
```

### Method 2 — Run Entire Test Class

```
1. Open PetTests.java
2. Right-click anywhere in the class
3. Select "Run PetTests"
   OR
   Click green ▶ arrow next to class declaration

Result: all 10 tests in PetTests run
```

### Method 3 — Run via testng.xml

```
1. Navigate to:
   api/src/test/resources/testng.xml
2. Right-click testng.xml
3. Select "Run testng.xml"

Result: full suite runs — all 29 tests
        in parallel (3 threads)
```

### Method 4 — Run via Maven in IntelliJ

```
1. Right panel → Maven → api → Lifecycle
2. Double-click "test"

Result: same as running:
        mvn test -pl api -am
```

### Reading the Test Results Panel

```
Bottom panel → "Run" tab shows:

Green  ✅ = test passed
Red    ❌ = test failed
Yellow ⚠️ = test skipped

Left side: test tree
  TestSuite
  ├── Pet Endpoint Tests
  │   ├── ✅ createPet_happyPath
  │   ├── ✅ getPetById_found
  │   └── ...
  └── Store Endpoint Tests

Click any test → see output on right side
Click red test → see stack trace + assertion error
```

---

## 4. Setting Up the Debugger

### Creating a Debug Configuration for testng.xml

```
1. Top toolbar → Click dropdown next to ▶ Run button
2. Select "Edit Configurations..."
3. Click + (Add New Configuration)
4. Select "TestNG"
5. Configure:
     Name:     "PetStore Debug Suite"
     Suite:    [browse to]
               api/src/test/resources/testng.xml
     Module:   api
6. Click "Apply" → "OK"
```

### Creating a Debug Configuration for Single Test

```
1. "Edit Configurations..." → + → TestNG
2. Configure:
     Name:     "Debug Single Test"
     Test kind: Method
     Class:    com.aitesting.api.petstore.PetTests
     Method:   createPet_happyPath
     Module:   api
3. Click "Apply" → "OK"
```

### Running in Debug Mode

```
Top toolbar:
  ▶  = Run (normal)
  🐛 = Debug (with breakpoints)

Always click 🐛 (bug icon) to debug
Keyboard: Shift+F9
```

---

## 5. Essential Breakpoint Locations

These are the most valuable places to set breakpoints
for understanding the framework deeply:

### Breakpoint 1 — EnvConfig (fires first)
```
File:   shared/src/main/java/com/aitesting/shared/config/EnvConfig.java
Line:   static { ← the opening brace of static block
Why:    See exactly what properties load and in what order
Watch:  props variable → expand to see all loaded values
```

### Breakpoint 2 — ApiClient initialization
```
File:   shared/src/main/java/com/aitesting/shared/http/ApiClient.java
Line:   BASE_SPEC = new RequestSpecBuilder()
Why:    See base URL, auth, timeout being configured
Watch:  BaseConfig.BASE_URL value
```

### Breakpoint 3 — Before HTTP request fires
```
File:   shared/src/main/java/com/aitesting/shared/http/ApiClient.java
Line:   return given().body(body).post(path);
Why:    Inspect the exact payload being sent
Watch:  body parameter → see JSON structure
        path parameter → see URL
```

### Breakpoint 4 — ResponseValidator assertion
```
File:   shared/src/main/java/com/aitesting/shared/assertions/ResponseValidator.java
Line:   assertThat("Expected HTTP status " + expected,
Why:    See actual vs expected values before assertion fires
Watch:  response.getStatusCode() → actual status
        expected → what test expects
```

### Breakpoint 5 — TestDataFactory
```
File:   shared/src/main/java/com/aitesting/shared/dataprovider/TestDataFactory.java
Line:   return Map.of( ← inside petPayload()
Why:    See exactly what random data gets generated
Watch:  All Map entries → id, name, status, category
```

### Breakpoint 6 — Test method entry
```
File:   api/src/test/java/com/aitesting/api/petstore/PetTests.java
Line:   first line of createPet_happyPath()
Why:    Step through the entire test from the beginning
Watch:  payload variable after TestDataFactory call
```

---

## 6. Step-by-Step Debug Walkthrough

### Full Debug Session — createPet_happyPath()

**Setup:**
```
1. Set breakpoints at all 6 locations above
2. Select "Debug Single Test" configuration
3. Click 🐛 Debug button
```

**Step 1 — EnvConfig breakpoint hits first**
```
Debugger stops at: static { in EnvConfig.java

Variables panel shows:
  env = "default"

Actions:
  → Press F8 (Step Over) to advance line by line
  → Watch props get populated:
     BASE_URL = "https://petstore.swagger.io/v2"
     REQUEST_TIMEOUT_MS = "5000"
     etc.

Key question to answer:
  "Where does BASE_URL come from?"
  Answer: config/default.properties loaded here
```

**Step 2 — ApiClient breakpoint hits**
```
Debugger stops at: BASE_SPEC = new RequestSpecBuilder()

Variables panel shows:
  BaseConfig.BASE_URL = "https://petstore.swagger.io/v2"

Actions:
  → F8 to step through builder configuration
  → Watch BASE_SPEC being assembled

Key question to answer:
  "When does ApiClient initialize?"
  Answer: first time ANY class references ApiClient
          (static initializer pattern)
```

**Step 3 — Test method breakpoint hits**
```
Debugger stops at: first line of createPet_happyPath()

Actions:
  → F8 to advance to TestDataFactory call
  → F7 (Step Into) to go INSIDE petPayload()
  → Watch random data being generated:
     id = 482916
     name = "Buddy"
     status = "available"
  → F8 to return to test method
  → Watch payload variable in Variables panel
```

**Step 4 — ApiClient.post() breakpoint hits**
```
Debugger stops at: return given().body(body).post(path)

Variables panel shows:
  path = "/pet"
  body = {id=482916, name=Buddy, status=available...}

Actions:
  → F7 to Step Into ApiClient.post()
  → See BASE_SPEC being used
  → F8 through the RestAssured call
  → This is where HTTP request actually fires!

Key question to answer:
  "What exactly gets sent to the API?"
  Answer: visible in body variable right here
```

**Step 5 — ResponseValidator breakpoint hits**
```
Debugger stops at: assertThat() in statusCode()

Variables panel shows:
  expected = 200
  response.getStatusCode() = 200  ← actual

Actions:
  → F8 to step through each assertion
  → Watch each check pass ✅
  → If a test fails → actual ≠ expected visible HERE

Key question to answer:
  "Why did the assertion fail?"
  Answer: compare expected vs actual right here
          before the AssertionError fires
```

---

## 7. IntelliJ Debug Windows Explained

### Variables Panel (bottom left)
```
Shows all variables in current scope:

  this          = current test class instance
  payload       = {id=482916, name=Buddy...}
  response      = RestAssured Response object
  createdPetId  = 0 (before assignment) → 482916 (after)

Tips:
  → Click ▶ next to object to expand it
  → Right-click variable → "Add to Watches"
  → Double-click value to edit it live!
```

### Watches Panel (bottom right)
```
Pin specific expressions to watch across steps:

Add these watches for API testing:
  response.getStatusCode()
  response.getTime()
  response.asPrettyString()
  BaseConfig.BASE_URL
  createdPetId
```

### Frames Panel (top left in debug)
```
Shows the call stack — like a breadcrumb trail:

  createPet_happyPath()     ← your test
    ApiClient.post()        ← called from test
      ApiClient.given()     ← called from post()
        RestAssured...      ← framework internals

Click any frame to jump to that level
This shows you EXACTLY how execution got to this point
```

### Console Panel
```
Shows:
  → SLF4J log output
  → EnvConfig initialization messages
  → ApiClient baseUri message
  → Any System.out.println() output

Switch between "Console" and "Debugger" tabs
at bottom of screen
```

---

## 8. Debugging Common Failures

### Failure: Wrong BASE_URL
```
Symptom: Connection refused or wrong server
Debug:   Breakpoint in EnvConfig.loadProperties()
Watch:   props after loading
Fix:     Check config/default.properties
         or BASE_URL environment variable
```

### Failure: 401 Unauthorized
```
Symptom: ResponseValidator.statusCode() fails
         expected 200 but was 401
Debug:   Breakpoint in ApiClient static block
Watch:   BaseConfig.API_KEY and BaseConfig.BEARER_TOKEN
Fix:     Set API_KEY or BEARER_TOKEN in
         environment variables
```

### Failure: Assertion error — wrong field value
```
Symptom: fieldEquals("name", "Buddy") fails
Debug:   Breakpoint in ResponseValidator.fieldEquals()
Watch:   actual = response.jsonPath().get(jsonPath)
         expected = passed parameter
Fix:     Check actual API response — field may be
         named differently than expected
```

### Failure: NullPointerException in test
```
Symptom: NullPointerException on createdPetId
Debug:   Breakpoint after ApiClient.post() call
Watch:   response.getStatusCode()
         response.asPrettyString()
Fix:     POST probably failed — check response body
         for error message from server
```

### Failure: Test not found
```
Symptom: "Cannot find class in classpath"
Debug:   Check testng.xml class name spelling
         Check package declaration in Java file
         Check Maven module structure
Fix:     Verify package com.aitesting.api.petstore
         matches directory structure
```

---

## 9. IntelliJ Shortcuts Cheat Sheet

### Debug Control
```
F8          → Step Over    (next line, don't go inside)
F7          → Step Into    (go inside method call)
Shift+F8    → Step Out     (finish current method, return)
F9          → Resume       (run until next breakpoint)
Alt+F9      → Run to Cursor (run until line cursor is on)
Shift+F9    → Debug        (start debug session)
```

### Breakpoints
```
F5 (Mac: Cmd+F8)  → Toggle breakpoint on current line
Ctrl+Shift+F8     → View all breakpoints
                    (manage, enable/disable, conditions)

Conditional breakpoint:
  Right-click red dot → "Edit Breakpoint"
  Add condition: createdPetId == 0
  → Only stops when condition is true!
  This is VERY powerful for loop debugging
```

### Navigation
```
Cmd+Click       → Go to definition
Cmd+B           → Go to declaration
Cmd+Alt+B       → Go to implementation
Cmd+E           → Recent files
Cmd+Shift+F     → Find in all files
Cmd+P           → Show method parameters
Alt+F7          → Find all usages
```

### Running
```
Ctrl+R (Mac)    → Run last configuration
Ctrl+D (Mac)    → Debug last configuration
Cmd+F2          → Stop running process
```

---

## 10. Environment Variables in IntelliJ

### Setting Environment Variables for Debug Run

```
1. Edit Configurations
2. Select your debug configuration
3. Find "Environment Variables" field
4. Click the folder icon on the right
5. Add variables:
     BASE_URL = https://petstore.swagger.io/v2
     LOG_ALL_REQUESTS = true    ← verbose for debugging
     ENV_NAME = default
6. Click OK → Apply
```

### Useful Debug Environment Settings

```
# Turn on full request/response logging
LOG_ALL_REQUESTS = true

# Slow down SLA for debugging (breakpoints take time!)
RESPONSE_TIME_SLA_MS = 60000

# Use local mock server instead of real API
BASE_URL = http://localhost:8080

# Verbose EnvConfig logging
LOG_LEVEL = DEBUG
```

### Why Increase SLA During Debugging

```
Problem:
  withinSla() checks response time <= 5000ms
  But when you hit a breakpoint, execution pauses
  for minutes while you inspect variables
  → test fails with "exceeded SLA" even though
    the API was actually fast

Solution:
  Set RESPONSE_TIME_SLA_MS = 60000 (60 seconds)
  during debug sessions only
  → gives you time to inspect without false failures
```

---

## The Debugger Mindset

> *From Turbo C to Microsoft Studio to IntelliJ —
> the tools change but the discipline never does:*
>
> **Step through every line.**
> **Watch every variable.**
> **Question every assumption.**
> **Trust what you see, not what you think.**
>
> A framework understood through the debugger
> is a framework truly owned.
> Not read. Not memorized. **Owned.**
