---
title: "ISP vs. LSP: How They Are Related in Software Design"
slug: isp-vs-lsp-how-they-are-related
date: "2026-11-01"
tags:
  - solid
  - design-patterns
  - oop
  - clean-code
  - java
preface: "While often blurred together in SOLID design discussions, ISP and LSP govern fundamentally different dimensions of software architecture, caller-centric dependencies versus callee-centric invariants. Here is how satisfying one doesn't guarantee the other, and why breaking ISP is the primary cause for LSP runtime violations."
---

When we study SOLID design principles, two terms often get blurred together: the **Liskov Substitution Principle (LSP)** and the **Interface Segregation Principle (ISP)**.

Because both deal with interfaces, subtyping, and keeping abstractions clean, a common misconception emerges: *“If I segregate my interfaces properly, won't Liskov substitution take care of itself automatically?”*

The short answer is **no**.

---

## The Core Split: Caller Demands vs. Callee Behavior

To distinguish ISP from LSP, you have to look at **who holds the contract**:

![Contract Duality: Caller-Centric ISP vs. Callee-Centric LSP](./isp-vs-lsp-perspectives.svg)

* **Interface Segregation Principle (ISP):** Focuses on the **caller** looking inward. It asks: *Is the client forced to depend on methods it may not use?*
* **Liskov Substitution Principle (LSP):** Focuses on the **callee** executing outward. It asks: *Does this subtype really preserve the behavioral invariants its parent type?*

| Principle | Perspective | Question It Asks | Primary Failure Mode |
| --- | --- | --- | --- |
| **ISP** | **Caller** (Client-centric) | *"Why am I seeing APIs I don't use?"* | Unnecessary coupling, recompilation overhead, bloated mocks. |
| **LSP** | **Callee** (Subtype-centric) | *"Can I safely replace my base type everywhere?"* | Runtime explosions, contract breaches, surprise `NPE`s. |

---

## Why Satisfying One Does NOT Satisfy the Other

Because ISP addresses structure while LSP addresses runtime semantics, you can satisfy either principle while completely violating the other.

### Scenario A: ISP is Satisfied, but LSP is Broken

An interface can be hyper-focused, minimal, and tailored to a specific client role, yet a rogue subtype can still destroy the abstraction's semantics.

```java
// Perfectly segregated, client-focused role interface (ISP Satisfied)
public interface Account {
    void withdraw(BigDecimal amount);
    BigDecimal getBalance();
}

// Subtype violates behavioral invariants (LSP Violated)
public class ReadOnlySavingsAccount implements Account {
    private BigDecimal balance;

    @Override
    public void withdraw(BigDecimal amount) {
        // Explodes at runtime, breaking the implicit contract of Account
        throw new UnsupportedOperationException("Withdrawals not allowed on this account");
    }

    @Override
    public BigDecimal getBalance() {
        return balance;
    }
}
```

```java
// The Caller:
public class FeeDeductionService {
    public void applyMaintenanceFee(Account account, BigDecimal fee) {
        // Precondition implied by Account: calling withdraw() decreases balance
        if (account.getBalance().compareTo(fee) >= 0) {
            account.withdraw(fee); // BOOM: UnsupportedOperationException
        }
    }
}
```

* **ISP status:** Passed. The caller needs balance checks and withdrawals, and the interface provides exactly that. No bloated printer/scanner methods exist.
* **LSP status:** Failed. `ReadOnlySavingsAccount` cannot be substituted for `Account` without breaking program correctness.

---

### Scenario B: LSP is Satisfied, but ISP is Broken

Conversely, you can build a massive, bloated interface where every implementer is powerful enough to implement every single method correctly without violating any invariants.

```java
// Monolithic interface (ISP Violated)
public interface MultiFunctionDevice {
    void print(Document doc);
    void scan(Document doc);
    void fax(Document doc);
    void staple(Document doc);
}

// Enterprise-grade hardware implementing everything faithfully (LSP Satisfied)
public class EnterpriseOfficeHub implements MultiFunctionDevice {
    @Override public void print(Document doc) { /* prints accurately */ }
    @Override public void scan(Document doc)  { /* scans accurately */ }
    @Override public void fax(Document doc)   { /* faxes accurately */ }
    @Override public void staple(Document doc){ /* staples accurately */ }
}

public class HighEndWorkstationPrinter implements MultiFunctionDevice {
    @Override public void print(Document doc) { /* prints accurately */ }
    @Override public void scan(Document doc)  { /* scans accurately */ }
    @Override public void fax(Document doc)   { /* faxes accurately */ }
    @Override public void staple(Document doc){ /* staples accurately */ }
}
```

```java
// The Caller:
public class InvoiceBillingService {
    private final MultiFunctionDevice device;

    public InvoiceBillingService(MultiFunctionDevice device) {
        this.device = device;
    }

    public void process(List<Document> invoices) {
        for (Document invoice : invoices) {
            device.print(invoice); // Only ever calls print()
        }
    }
}
```

* **LSP status:** Passed. You can swap `EnterpriseOfficeHub` and `HighEndWorkstationPrinter` interchangeably anywhere in the system without changing program correctness.
* **ISP status:** Failed. `InvoiceBillingService` depends on a fat interface. If the security team updates `fax()` signature to mandate an authorization token, `InvoiceBillingService` is forced to recompile and redeploy despite never transmitting a fax.

---

## The Domino Effect: How Breaking ISP Triggers LSP Violations

While ISP and LSP are logically independent, **they are causally correlated in legacy codebases**. Violating ISP creates the exact pressure that leads developers to break LSP.

Here is the lifecycle of when it happens:

![The Domino Effect: How Fat Interfaces Force Liskov Breaches](./domino-effect-isp-violation-to-lsp-breach.svg)

```java
// The forced implementation:
public class CiBotWorker implements Worker {
    @Override public void code() { /* run build/lint */ }
    @Override public void reviewPr() { /* post bot comment */ }

    @Override
    public void deployToProd() {
        // Forced to implement due to ISP violation -> results in an LSP breach
        throw new UnsupportedOperationException("Bots cannot trigger prod deployments");
    }

    @Override
    public void approveBudget() {
        // Stubbed out / no-op
    }
}
```

When an interface forces an implementing class to fulfill duties it has no business handling, we are forced to write dummy methods, return empty strings, or throw `UnsupportedOperationException`.

The structural flaw (**ISP**) directly generated the behavioral trap (**LSP**).

---

## The Design Remedy

The path to clean architecture involves aligning the caller's requirements with fine-grained interfaces, which in turn gives every callee clean boundaries to maintain.

![The Design Remedy: Role Interfaces and True Substitutability](./design-remedy-segregated-interfaces.svg)

1. **Role Interfaces for Callers (ISP):** Clients depend only on the sliced capabilities they consume (`Printer`, `Withdrawable`).
2. **True Substitutability for Callees (LSP):** Subtypes only commit to contracts they can 100% fulfill. If an account cannot be withdrawn from, it simply does not implement `Withdrawable`.

ISP cures bloated call-sites; LSP protects behavioral integrity. Use ISP to do away unnecessary expectations so your implementations never have an excuse to break LSP.
