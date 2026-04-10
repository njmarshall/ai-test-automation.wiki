# Alternative Design Patterns

> CRTP and the full ResponseValidator/TestDataFactory hierarchy
> are **fully implemented** across all three industry capstones.
> This page documents the design decisions, mechanics, and
> the reasoning behind choosing CRTP over delegation.

---

## Table of Contents

1. [The Design Problem](#1-the-design-problem)
2. [Option B — Delegation (rejected)](#2-option-b--delegation-rejected)
3. [Option A — CRTP (implemented)](#3-option-a--crtp-implemented)
4. [CRTP Applied to ResponseValidator](#4-crtp-applied-to-responsevalidator)
5. [Full Hierarchy — All Capstones](#5-full-hierarchy--all-capstones)
6. [Side-by-Side Comparison](#6-side-by-side-comparison)
7. [Interview Talking Points](#7-interview-talking-points)

---

## 1. The Design Problem

### The Mixing Anti-Pattern

When a test class needs both generic data AND domain-specific data,
two imports appear:

```java
// PetTests.java — BEFORE fix (mixing anti-pattern)
import com.aitesting.shared.dataprovider.TestDataFactory;    // generic
import com.aitesting.api.petstore.PetTestDataFactory;        // domain

// Usage — reader must know which factory for what:
long ghost = TestDataFactory.nonExistentId();     // generic
Map  pet   = PetTestDataFactory.petPayload(...);  // domain
```

**Problems:**
```
→ Two imports — cognitive overhead
→ "Which factory for what?" — violates Principle of Least Surprise
→ Delegation required updating N subclass files per new generic method
→ Same problem exists in assertion layer
```

---

## 2. Option B — Delegation (rejected)

**Why delegation was initially considered:**

```java
// PetTestDataFactory delegates all generic methods
public final class PetTestDataFactory {

    public static long randomId() {
        return TestDataFactory.randomId();       // delegate
    }
    public static long nonExistentId() {
        return TestDataFactory.nonExistentId();  // delegate
    }
    public static Map<String, Object> petPayload(...) { ... }
}
```

**Why delegation was rejected:**

```
Fatal scaling weakness (identified by architect review):

shared/TestDataFactory adds new method: withZipCode()

Delegation requires updating EVERY subclass:
  PetTestDataFactory.withZipCode()         ← edit file
  InsuranceTestDataFactory.withZipCode()   ← edit file
  FhirTestDataFactory.withZipCode()        ← edit file
  PaymentTestDataFactory.withZipCode()     ← edit file

With 10 capstones = 10 file edits per generic addition.
CRTP reduces that to 0 file edits.
```

---

## 3. Option A — CRTP (implemented)

### What is CRTP?

**Curiously Recurring Template Pattern** — a C++ pattern ported to Java
using generics. Used in Guava (Google), AssertJ, and enterprise frameworks.

```
Core idea:
  A base class takes its OWN SUBCLASS as a type parameter.
  Every method returns T (the subclass) instead of the base class.
  Subclasses inherit ALL generic methods automatically.
  Adding a method to the base propagates to ALL subclasses instantly.
```

### Implementation

```java
// Base class — CRTP
public abstract class TestDataFactory<T extends TestDataFactory<T>> {

    @SuppressWarnings("unchecked")
    protected final T self() {
        return (T) this;   // returns the concrete subclass
    }

    // Generic methods return T — subclass type preserved
    public T withRandomId() {
        this.id = faker.number().numberBetween(1L, 999_999L);
        return self();
    }

    public T withNonExistentId() {
        this.id = 999_999_999L;
        return self();
    }

    // New generic method — all subclasses get it FREE:
    public T withZipCode(String zip) {
        this.zipCode = zip;
        return self();
    }

    public abstract Map<String, Object> build();
}
```

```java
// PetStore subclass — T = PetTestDataFactory
public final class PetTestDataFactory
        extends TestDataFactory<PetTestDataFactory> {

    public static PetTestDataFactory create() {
        return new PetTestDataFactory()
            .withRandomId()
            .withRandomName()
            .withRandomStatus();
    }

    public PetTestDataFactory withName(String name) {
        this.name = name;
        return this;   // returns PetTestDataFactory, not base
    }

    @Override
    public Map<String, Object> build() { ... }
}
```

### Usage in tests — ONE import, full type safety

```java
// PetTests.java — single import:
import com.aitesting.api.petstore.PetTestDataFactory;

Map<String, Object> pet = PetTestDataFactory.create()
    .withRandomId()           // inherited from TestDataFactory<T>
    .withName("Buddy")        // PetStore native
    .withStatus("available")  // PetStore native
    .build();

Map<String, Object> ghost = PetTestDataFactory.create()
    .withNonExistentId()      // inherited from TestDataFactory<T>
    .withName("Ghost")
    .build();
```

### What `@SuppressWarnings("unchecked")` means

Java generics are erased at runtime — the JVM only sees raw types.
When `self()` casts `(T) this`, the compiler cannot verify the cast
at runtime due to type erasure. The cast IS safe by mathematical
construction of CRTP — T is always the concrete subclass and
`this` IS that subclass. The annotation is a professional
signature saying: "I verified this cast. The compiler cannot."

---

## 4. CRTP Applied to ResponseValidator

The same problem appears in the assertion layer.
Without CRTP, base methods return the base type and subclass
methods become invisible after calling a base method:

```java
// BROKEN — without CRTP:
PetResponseValidator.from(response)
    .statusCode(200)        // returns ResponseValidator (base!)
    .hasValidPetStatus()    // ❌ compile error

// FIXED — with CRTP:
PetResponseValidator.from(response)
    .statusCode(200)        // returns PetResponseValidator (T!) ✅
    .hasValidPetStatus()    // ✅ compiles — chain preserved
```

### Implementation

```java
// Base class
public class ResponseValidator<T extends ResponseValidator<T>> {

    @SuppressWarnings("unchecked")
    protected final T self() { return (T) this; }

    public T statusCode(int expected) {
        assertThat(...);
        return self();  // returns subclass type
    }

    public T withinSla() {
        assertThat(...);
        return self();
    }
}

// PetStore subclass
public class PetResponseValidator
        extends ResponseValidator<PetResponseValidator> {

    public static PetResponseValidator from(Response r) {
        return new PetResponseValidator(r);
    }

    public PetResponseValidator hasValidPetStatus() { ... }
    public PetResponseValidator nameEquals(String name) { ... }
}
```

---

## 5. Full Hierarchy — All Capstones

### TestDataFactory hierarchy

```
TestDataFactory<T>                     ← shared/dataprovider/
  ├── PetTestDataFactory               ← api/petstore/
  │     create(), withName(), withStatus()
  │     petPayload(), orderPayload(), userPayload()
  │
  ├── InsuranceTestDataFactory         ← api/insurance/
  │     createQuote(), withCoverageType(), withDeductible()
  │     standardQuoteRequest(), teenDriverQuoteRequest()
  │     highRiskQuoteRequest(), bindPolicyRequest()
  │
  └── FhirTestDataFactory              ← api/healthcare/
        create(), withAge(), withGender()
        adultPatient(), pediatricPatient(), seniorPatient()
        professionalClaim(), electiveMriPriorAuth()
```

### ResponseValidator hierarchy

```
ResponseValidator<T>                   ← shared/assertions/
  ├── PetResponseValidator             ← api/petstore/
  │     hasValidPetStatus(), hasPetId(), nameEquals()
  │     hasCompleteStructure()
  │
  ├── InsuranceResponseValidator       ← api/insurance/
  │     hasQuoteId(), hasApprovedStatus(), premiumIsPositive()
  │     hasPolicyId(), isPolicyActive(), isPolicyCancelled()
  │     hasClaimId(), claimAmountIsPositive()
  │
  └── HealthResponseValidator          ← api/healthcare/
        hasFhirResourceType(), hasPatientId()
        hasValidGender(), hasBirthDate()
        isApproved(), isDenied(), isQueued()
        hasCompletePatientStructure()
        hasCompletePriorAuthStructure()
```

---

## 6. Side-by-Side Comparison

| Aspect | Delegation (rejected) | CRTP (implemented) |
|---|---|---|
| New generic method | N subclass files to update | 0 files to update |
| Type safety | Runtime | Compile time |
| Chain after base method | Returns base type | Returns subclass type |
| Code duplication | High (delegate methods) | None |
| Junior readability | Easy | Needs explanation |
| Scales to 10+ capstones | Poor | Excellent |
| Google/Meta recognition | Common | Immediate |

---

## 7. Interview Talking Points

### On CRTP

> *"I identified that static delegation required updating N subclass
> files for every new generic method — a scaling weakness that
> worsens with every new industry capstone added. I redesigned
> both the data factory and assertion layers using CRTP —
> the Curiously Recurring Template Pattern used at Google and Meta.
> The base class parameterizes itself with its own subclass type,
> so every method returns the concrete subtype. New generic methods
> now propagate to all capstones automatically via inheritance
> with zero maintenance burden."*

### On @SuppressWarnings

> *"The @SuppressWarnings unchecked annotation in self() is not
> a hack — it is a professional signature. Java's type erasure
> means the compiler cannot verify the cast at runtime, but
> the cast is mathematically guaranteed safe by the CRTP type
> bound: T extends TestDataFactory of T. I own that cast
> consciously."*

### On predicting ResponseValidator

> *"When I saw the two-factory import problem in test classes,
> I immediately predicted the same design tension would appear
> in the assertion layer — and designed the ResponseValidator
> hierarchy before it became a problem. That is architecture
> thinking: solve the class of problem, not just the instance."*
