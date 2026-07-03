# OOP, SOLID & Design Patterns — Interview Q&A

> Every concept a recruiter/technical interviewer can ask about object-oriented design, for a Senior Full-Stack role: the four pillars of OOP, all five SOLID principles, the 23 Gang-of-Four design patterns, the KISS/DRY/YAGNI principles that keep the others in check, and Object Calisthenics' nine rules. Code examples use TypeScript. Pair with `javascript.md`/`system_design.md` for language- and architecture-level questions.

---

## Index

- [Github repositories](#github-repositories)
- [Object-Oriented Programming (OOP)](#object-oriented-programming-oop) (Q1–17)
- [SOLID Principles](#solid-principles) (Q18–27)
- [Design Patterns — Overview](#design-patterns--overview) (Q28–33)
- [Creational Design Patterns](#creational-design-patterns) (Q34–39)
- [Structural Design Patterns](#structural-design-patterns) (Q40–47)
- [Behavioral Design Patterns](#behavioral-design-patterns) (Q48–58)
- [KISS, DRY & YAGNI](#kiss-dry--yagni) (Q59–63)
- [Object Calisthenics](#object-calisthenics) (Q64–74)
- [Must-Know Questions Checklist](#must-know-questions-checklist)

---

## Github repositories

### Design Patterns & OOP

- https://github.com/torokmark/design_patterns_in_typescript
- https://github.com/kamranahmedse/design-patterns-for-humans
- https://github.com/iluwatar/java-design-patterns

---

## Object-Oriented Programming (OOP)

### 1. What is Object-Oriented Programming, and what problem does it solve?

OOP is a programming paradigm that models software as a collection of interacting **objects** — bundles of state (data) and behavior (methods) — rather than as a sequence of instructions operating on separate data structures (procedural style). It solves the problem of managing complexity in large codebases: by grouping related data and behavior together and hiding internal details behind well-defined interfaces, changes to one object's implementation don't ripple through the entire codebase, and code becomes easier to reason about, test, and extend.

### 2. What are the four pillars of OOP?

**Encapsulation** — bundling data with the methods that operate on it, and hiding internal state behind a public interface. **Abstraction** — exposing only the essential behavior of an object while hiding implementation complexity. **Inheritance** — deriving a new class from an existing one to reuse and extend behavior. **Polymorphism** — treating objects of different types through a common interface, letting the same code work with different underlying implementations.

### 3. What is encapsulation, and how is it implemented in TypeScript?

Encapsulation means restricting direct access to an object's internal state and exposing only a controlled public interface, so the object's invariants can't be broken from outside. TS implements it with access modifiers (`private`, `protected`, `public`) and getters/setters:

```ts
class BankAccount {
  private balance: number;

  constructor(initialBalance: number) {
    this.balance = initialBalance;
  }

  deposit(amount: number): void {
    if (amount <= 0) throw new Error("Deposit must be positive");
    this.balance += amount;
  }

  get currentBalance(): number {
    return this.balance;
  }
}

const acc = new BankAccount(100);
acc.deposit(50);
// acc.balance = -1000; // Compile error: 'balance' is private
```

Without encapsulation, any code could set `balance` directly to an invalid value; the class controls all mutations through `deposit`, so it can enforce its own rules (e.g. "no negative deposits").

### 4. What is abstraction, and how does it differ from encapsulation?

Abstraction is about **what** an object does — hiding complexity behind a simple interface. Encapsulation is about **how** that hiding is enforced — restricting access to internals. They're closely related and often confused: encapsulation is a mechanism (access modifiers), abstraction is a design goal (a simple interface over complex behavior). A `Car` class abstracts away engine mechanics behind a `drive()` method (abstraction); marking the engine internals `private` is what prevents callers from bypassing that interface (encapsulation).

### 5. What is inheritance, and what problem does it solve?

Inheritance lets a class (subclass) acquire the properties and methods of another class (superclass), enabling code reuse and establishing an "is-a" relationship.

```ts
class Animal {
  constructor(protected name: string) {}
  makeSound(): string {
    return "...";
  }
}

class Dog extends Animal {
  makeSound(): string {
    return `${this.name} says Woof!`;
  }
}
```

It solves the problem of duplicating shared behavior across related types, but overuse leads to fragile, deeply nested hierarchies (see Q9, "composition over inheritance").

### 6. What is polymorphism? Distinguish compile-time and runtime polymorphism.

Polymorphism ("many forms") lets code work with objects of different types through a shared interface, without knowing the concrete type at compile time. **Compile-time (static) polymorphism** is resolved during compilation — method overloading (same name, different parameter signatures). **Runtime (dynamic) polymorphism** is resolved during execution based on the actual object type — method overriding through inheritance/interfaces.

```ts
interface Shape {
  area(): number;
}
class Circle implements Shape {
  constructor(private radius: number) {}
  area(): number { return Math.PI * this.radius ** 2; }
}
class Square implements Shape {
  constructor(private side: number) {}
  area(): number { return this.side ** 2; }
}

function printArea(shape: Shape): void {
  console.log(shape.area()); // resolved at runtime based on the actual type
}
```

### 7. What's the difference between method overloading and method overriding?

**Overloading**: multiple methods with the same name but different parameter lists, resolved at compile time. TypeScript supports overload *signatures* but only a single runtime implementation:

```ts
function combine(a: string, b: string): string;
function combine(a: number, b: number): number;
function combine(a: any, b: any): any {
  return a + b;
}
```

**Overriding**: a subclass redefines a method it inherited from its superclass with the same signature, resolved at runtime based on the actual object type (see Q6's `Circle`/`Square`).

### 8. What's the difference between an abstract class and an interface?

An **abstract class** can provide shared implementation *and* declare abstract methods subclasses must implement; a class can extend only one abstract class (single inheritance). An **interface** declares only a shape/contract with no implementation; a class can implement multiple interfaces. Use an abstract class when subclasses share common state/behavior; use an interface when you only need to guarantee a shape, possibly across unrelated classes.

```ts
abstract class Employee {
  constructor(protected name: string) {}
  abstract calculatePay(): number; // must be implemented by subclasses
  describe(): string { return `${this.name} earns ${this.calculatePay()}`; } // shared
}

interface Payable {
  calculatePay(): number;
}
```

### 9. Why "favor composition over inheritance"?

Inheritance creates tight coupling between a subclass and its entire superclass chain — a change in a base class can silently break every subclass (the "fragile base class" problem), and deep hierarchies force awkward is-a relationships. Composition builds behavior by assembling smaller, independent objects instead:

```ts
// Composition: inject only the behaviors that apply
interface FlyBehavior { fly(): void; }
class JetpackFly implements FlyBehavior { fly() { console.log("Flying with a jetpack!"); } }
class NoFly implements FlyBehavior { fly() { console.log("Can't fly."); } }

class Duck {
  constructor(private flyBehavior: FlyBehavior) {}
  performFly(): void { this.flyBehavior.fly(); }
}

new Duck(new NoFly()).performFly(); // "Can't fly." — no subclass needed for the flightless case
```

This is exactly the idea behind the **Strategy** pattern (Q55).

### 10. What's the difference between an "is-a" and a "has-a" relationship?

"Is-a" describes inheritance — a `Car` is-a `Vehicle`, so `Car extends Vehicle`. "Has-a" describes composition — a `Car` has-a `Engine`, so `Car` holds an `Engine` instance as a property rather than inheriting from it. Modeling a relationship as "has-a" when it's really "is-a" (or vice versa) is a common source of awkward designs — e.g. a `Stack` "has-a" underlying array; it shouldn't extend `Array`, because a stack must not expose array operations like `splice` at arbitrary indices.

### 11. What are coupling and cohesion, and why do we want low coupling and high cohesion?

**Coupling** measures how much one module depends on the internal details of another — low coupling means modules can change independently. **Cohesion** measures how closely the responsibilities within a single module relate to each other — high cohesion means a class does one well-defined thing. Low coupling + high cohesion is the general goal of good OOP design: it minimizes the blast radius of any single change and makes each unit easy to understand, test, and reuse in isolation. SOLID's SRP and DIP are direct tools for achieving both.

### 12. What are access modifiers, and why do they matter?

`public` (default) — accessible from anywhere. `private` — accessible only within the declaring class. `protected` — accessible within the declaring class and its subclasses. They enforce encapsulation by making the compiler reject external code that tries to touch internals it shouldn't, turning "please don't touch this" from a documentation comment into an enforced contract.

```ts
class Base {
  public a = 1;
  protected b = 2;
  private c = 3;
}
class Sub extends Base {
  show() {
    console.log(this.a, this.b); // OK
    // console.log(this.c); // Error: 'c' is private in 'Base'
  }
}
```

### 13. What is the diamond problem, and how do different languages avoid it?

The diamond problem occurs with multiple inheritance: if classes `B` and `C` both inherit from `A` and override the same method, and class `D` inherits from both `B` and `C`, it's ambiguous which version `D` should use. Languages avoid it differently: Java, C#, and TypeScript disallow multiple inheritance of classes entirely (only single class inheritance, but multiple interface implementation, since interfaces carry no conflicting implementation); C++ allows multiple inheritance but requires explicit resolution (`virtual` inheritance or scope qualification).

### 14. What is duck typing, and how does TypeScript's structural typing relate to it?

Duck typing ("if it walks like a duck and quacks like a duck, it's a duck") means an object's suitability is determined by the presence of the methods/properties it needs, not by its declared type or explicit inheritance. TypeScript's type system is **structural**, not nominal — a type check passes if the shape matches, regardless of whether the object was ever declared to implement an interface:

```ts
interface Flyer { fly(): void; }
class Bird { fly() { console.log("flap flap"); } }
class Plane { fly() { console.log("vroom"); } }

function launch(f: Flyer) { f.fly(); }
launch(new Bird());  // OK — Bird "happens to" have fly()
launch(new Plane()); // OK — neither class declared "implements Flyer"
```

### 15. What's the difference between class-based and prototype-based OOP?

**Class-based** OOP (Java, C#, TS at the type-checking level) defines a blueprint (class) at compile/design time, and objects are instances of that blueprint. **Prototype-based** OOP (raw JavaScript) has no true classes — objects inherit directly from other objects via a prototype chain, and behavior can be added or changed on individual objects at runtime. TypeScript's `class` syntax is compile-time sugar; it still compiles down to JavaScript's prototype chain underneath, so the two models coexist rather than one replacing the other.

### 16. What is the role of `super()` in a subclass constructor?

`super()` calls the parent class's constructor, and in TypeScript/JavaScript it **must** be called before `this` can be used in a derived class's constructor — the base class is responsible for initializing the state that the subclass depends on.

```ts
class Vehicle {
  constructor(protected wheels: number) {}
}
class Car extends Vehicle {
  constructor(private brand: string) {
    super(4); // must run first, before `this` is usable
  }
}
```

### 17. What are static members, and when should you use them over instance members?

Static members belong to the class itself, not to any instance — there's exactly one copy shared across all usages, accessed via the class name rather than an object reference. Use them for functionality that doesn't depend on instance state: utility/helper methods, constants, factory methods, or counters tracking all instances.

```ts
class MathUtils {
  static readonly PI = 3.14159;
  static square(n: number): number { return n * n; }
}
MathUtils.square(4); // no instance needed
```

---

## SOLID Principles

### 18. What does SOLID stand for, and why does it matter?

SOLID is an acronym for five object-oriented design principles popularized by Robert C. Martin: **S**ingle Responsibility, **O**pen/Closed, **L**iskov Substitution, **I**nterface Segregation, **D**ependency Inversion. They matter because each addresses a specific way OOP code tends to rot over time — tangled responsibilities, fragile extension points, broken substitutability, bloated interfaces, and rigid dependencies — and together they push a design toward being easy to change without cascading breakage.

### 19. What is the Single Responsibility Principle (SRP)?

"A class should have only one reason to change" — each class should own exactly one responsibility/actor it's accountable to. Mixing concerns (e.g. business logic + persistence + formatting) means unrelated changes force edits to the same class, increasing risk and merge conflicts.

```ts
// Violation: one class does calculation, persistence, and formatting
class Invoice {
  calculateTotal(items: number[]): number { return items.reduce((a, b) => a + b, 0); }
  saveToDatabase(invoice: unknown): void { /* SQL here */ }
  printReceipt(invoice: unknown): string { return "..."; }
}

// Fixed: each responsibility is its own class
class InvoiceCalculator {
  calculateTotal(items: number[]): number { return items.reduce((a, b) => a + b, 0); }
}
class InvoiceRepository {
  save(invoice: unknown): void { /* SQL here */ }
}
class InvoicePrinter {
  print(invoice: unknown): string { return "..."; }
}
```

### 20. What is the Open/Closed Principle (OCP)?

"Software entities should be open for extension, but closed for modification" — you should be able to add new behavior without editing existing, tested code. This is usually achieved by coding to an abstraction and adding new implementations, rather than branching on type inside existing logic.

```ts
// Violation: adding a new shape means editing this function
function area(shape: { kind: string; radius?: number; side?: number }): number {
  if (shape.kind === "circle") return Math.PI * shape.radius! ** 2;
  if (shape.kind === "square") return shape.side! ** 2;
  throw new Error("Unknown shape"); // every new shape means editing this function
}

// Fixed: extend via new classes, no existing code changes
interface Shape { area(): number; }
class Circle implements Shape {
  constructor(private radius: number) {}
  area() { return Math.PI * this.radius ** 2; }
}
class Square implements Shape {
  constructor(private side: number) {}
  area() { return this.side ** 2; }
}
class Triangle implements Shape { // new shape: zero changes to existing classes
  constructor(private base: number, private height: number) {}
  area() { return (this.base * this.height) / 2; }
}
```

### 21. What is the Liskov Substitution Principle (LSP)?

"Subtypes must be substitutable for their base types without altering the correctness of the program" — if `S` is a subtype of `T`, any code using `T` should work correctly when given an `S`, with no surprising behavior changes. The classic violation is Rectangle/Square:

```ts
class Rectangle {
  constructor(protected width: number, protected height: number) {}
  setWidth(w: number) { this.width = w; }
  setHeight(h: number) { this.height = h; }
  area(): number { return this.width * this.height; }
}

// Violates LSP: a Square forces width and height to stay equal,
// silently breaking any code that expects setWidth to be independent of height
class Square extends Rectangle {
  setWidth(w: number) { this.width = w; this.height = w; }
  setHeight(h: number) { this.width = h; this.height = h; }
}

function test(r: Rectangle) {
  r.setWidth(5);
  r.setHeight(10);
  console.assert(r.area() === 50); // passes for Rectangle, FAILS for Square (area = 100)
}
```

The fix is to not model `Square` as a `Rectangle` subclass at all — both should implement a common `Shape` interface instead, since a square doesn't actually behave like a general rectangle.

### 22. What is the Interface Segregation Principle (ISP)?

"Clients should not be forced to depend on methods they do not use" — prefer several small, focused interfaces over one large general-purpose one, so implementing classes only need to satisfy the parts relevant to them.

```ts
// Violation: a fat interface forces irrelevant implementations
interface Worker {
  work(): void;
  eat(): void;
}
class RobotWorker implements Worker {
  work() { console.log("Working..."); }
  eat() { throw new Error("Robots don't eat"); } // forced, meaningless implementation
}

// Fixed: segregated interfaces
interface Workable { work(): void; }
interface Eatable { eat(): void; }
class HumanWorker implements Workable, Eatable {
  work() { console.log("Working..."); }
  eat() { console.log("Eating lunch..."); }
}
class RobotWorker2 implements Workable {
  work() { console.log("Working..."); } // no eat() to fake
}
```

### 23. What is the Dependency Inversion Principle (DIP)?

"High-level modules should not depend on low-level modules; both should depend on abstractions" — and "abstractions should not depend on details; details should depend on abstractions." Business logic shouldn't be wired directly to a concrete implementation (a specific database driver, a specific email provider) — it should depend on an interface, with the concrete choice injected from outside.

```ts
// Violation: high-level NotificationService is directly coupled to a concrete EmailSender
class EmailSender {
  send(message: string): void { console.log(`Email: ${message}`); }
}
class NotificationService {
  private sender = new EmailSender(); // hard dependency — can't swap, can't test in isolation
  notify(message: string): void { this.sender.send(message); }
}

// Fixed: both depend on an abstraction
interface MessageSender { send(message: string): void; }
class EmailSender2 implements MessageSender {
  send(message: string): void { console.log(`Email: ${message}`); }
}
class SmsSender implements MessageSender {
  send(message: string): void { console.log(`SMS: ${message}`); }
}
class NotificationService2 {
  constructor(private sender: MessageSender) {} // injected — swappable and mockable
  notify(message: string): void { this.sender.send(message); }
}
```

### 24. What's the difference between Dependency Inversion and Dependency Injection?

They're related but distinct: **Dependency Inversion** is the *design principle* (depend on abstractions, not concretions — Q23). **Dependency Injection** is a *technique* for supplying those abstractions to a class from the outside (via constructor, setter, or a DI container/framework like NestJS's or Angular's), rather than having the class construct its own dependencies. You can do DI without following DIP (injecting a concrete class instead of an interface still "injects", but doesn't invert the dependency), and DIP is the principle that DI is most commonly used to satisfy.

### 25. What's a common real-world SRP violation that's easy to miss?

"God classes"/"God objects" — often a `UserService` or `OrderManager` that starts with one responsibility and accumulates unrelated logic over months (validation, notifications, logging, caching, formatting) because it's the path of least resistance to "just add a method here." A practical smell test: if you can't summarize a class's purpose in one sentence without using "and", it likely has more than one responsibility.

### 26. How does the Open/Closed Principle relate to the Strategy pattern?

The Strategy pattern (Q55) is one of the most direct implementations of OCP: instead of a function/class with a growing `if/switch` on type (which requires editing existing code for every new case, violating OCP), behavior is extracted into interchangeable strategy objects implementing a common interface. Adding a new strategy means adding a new class, with zero changes to the code that consumes strategies through the interface.

### 27. What's a red flag in code review that suggests SOLID is being violated?

A large `switch`/`if-else` chain branching on a `type` field to decide behavior is the single biggest tell — it usually means OCP is being violated (new cases require editing the function) and often SRP too (the function now owns every type's logic). Other flags: a constructor that does `new ConcreteClass()` for its own dependencies (DIP violation), an interface where most implementers throw `NotImplementedError` on some methods (ISP violation), and a subclass that overrides a method just to make it a no-op or throw (frequently an LSP violation).

---

## Design Patterns — Overview

### 28. What is a design pattern, and why use one?

A design pattern is a reusable, named solution to a recurring design problem — not finished code, but a template/vocabulary for structuring a solution that's been proven to work across many contexts. Using established patterns gives a team a shared vocabulary ("just use a Factory here") that communicates intent faster than describing the structure from scratch, and leans on solutions already battle-tested against edge cases you might not think of yourself.

### 29. What are the three categories of the Gang of Four (GoF) design patterns?

The 1994 "Gang of Four" book (*Design Patterns: Elements of Reusable Object-Oriented Software*) organized 23 patterns into three categories: **Creational** (Q34–39) — patterns concerned with *how objects are created* (Singleton, Factory Method, Abstract Factory, Builder, Prototype). **Structural** (Q40–47) — patterns concerned with *how objects/classes are composed* into larger structures (Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy). **Behavioral** (Q48–58) — patterns concerned with *how objects communicate and distribute responsibility* (Chain of Responsibility, Command, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor).

### 30. What's the difference between a design pattern and an architectural pattern?

A design pattern (GoF-style) solves a problem at the class/object level within a single application — how a handful of classes collaborate. An architectural pattern (MVC, microservices, layered architecture, event-driven architecture) solves a problem at the level of an entire application or system's structure — how major components/services are organized and communicate. Architectural patterns often use several design patterns internally (e.g. MVC frequently uses Observer to notify views of model changes).

### 31. What are the downsides or risks of overusing design patterns?

Patterns add indirection — extra classes/interfaces — which costs readability when applied where the problem doesn't need that flexibility. Forcing a pattern onto a simple problem ("pattern fever") produces more code to navigate for no real benefit, and can violate YAGNI (Q61) by building extensibility nobody asked for. The right instinct is to reach for a pattern when its specific problem is already present (a genuine need to swap implementations, decouple creation from use, etc.), not preemptively.

### 32. What is an anti-pattern? Give an example.

An anti-pattern is a common response to a recurring problem that looks reasonable but is actually counterproductive — the "bad" mirror of a design pattern. Examples: the **God Object** (Q25) — one class doing everything; **Spaghetti Code** — tangled control flow with no clear structure; **Golden Hammer** — using one familiar tool/pattern for every problem regardless of fit (e.g. wrapping everything in Singleton "just in case"); **Premature Optimization** — adding complexity for performance no one has measured a need for.

### 33. How do design patterns relate to SOLID principles?

Design patterns are largely concrete techniques for satisfying SOLID principles in practice. Strategy and Template Method operationalize OCP (Q26). Dependency Inversion is usually implemented through patterns like Factory or Abstract Factory, which let high-level code depend on an interface while a factory handles concrete construction. Observer and Mediator support low coupling/high cohesion (Q11) by decoupling components that would otherwise reference each other directly. Patterns aren't a separate topic from SOLID — they're the "how" for principles that are otherwise just abstract guidelines.

---

## Creational Design Patterns

### 34. Singleton — what problem does it solve?

**Problem it solves:** ensures a class has exactly one instance and provides a single global access point to it — useful for shared resources like a configuration object, connection pool, or logger where having multiple instances would cause conflicts or waste resources.

```ts
class Logger {
  private static instance: Logger;
  private constructor() {} // prevents `new Logger()` from outside

  static getInstance(): Logger {
    if (!Logger.instance) {
      Logger.instance = new Logger();
    }
    return Logger.instance;
  }

  log(message: string): void { console.log(`[LOG]: ${message}`); }
}

const logger1 = Logger.getInstance();
const logger2 = Logger.getInstance();
console.log(logger1 === logger2); // true — same instance
```

Note: Singleton is controversial — it introduces global mutable state and hidden dependencies, making tests harder to isolate. Many teams prefer creating a single instance once and passing it via dependency injection instead of enforcing uniqueness through the class itself.

### 35. Factory Method — what problem does it solve?

**Problem it solves:** lets a class defer instantiation of a specific type to subclasses (or a separate factory), so the code that needs an object doesn't need to know its concrete class or constructor.

```ts
interface Notification { send(message: string): void; }
class EmailNotification implements Notification {
  send(message: string) { console.log(`Email: ${message}`); }
}
class SmsNotification implements Notification {
  send(message: string) { console.log(`SMS: ${message}`); }
}

abstract class NotificationCreator {
  abstract createNotification(): Notification; // the "factory method"
  notify(message: string): void {
    const notification = this.createNotification();
    notification.send(message);
  }
}
class EmailNotificationCreator extends NotificationCreator {
  createNotification(): Notification { return new EmailNotification(); }
}
```

### 36. Abstract Factory — what problem does it solve?

**Problem it solves:** provides an interface for creating *families* of related objects without specifying their concrete classes — used when a system needs to stay consistent about which "family" (theme, platform, vendor) it's using across multiple related products.

```ts
interface Button { render(): string; }
interface Checkbox { render(): string; }

class WindowsButton implements Button { render() { return "Windows button"; } }
class WindowsCheckbox implements Checkbox { render() { return "Windows checkbox"; } }
class MacButton implements Button { render() { return "Mac button"; } }
class MacCheckbox implements Checkbox { render() { return "Mac checkbox"; } }

interface UIFactory {
  createButton(): Button;
  createCheckbox(): Checkbox;
}
class WindowsUIFactory implements UIFactory {
  createButton(): Button { return new WindowsButton(); }
  createCheckbox(): Checkbox { return new WindowsCheckbox(); }
}
class MacUIFactory implements UIFactory {
  createButton(): Button { return new MacButton(); }
  createCheckbox(): Checkbox { return new MacCheckbox(); }
}
// Consuming code only depends on UIFactory — impossible to accidentally mix a WindowsButton with a MacCheckbox
```

### 37. Builder — what problem does it solve?

**Problem it solves:** separates the construction of a complex object (with many optional parameters/steps) from its final representation, avoiding constructors with a huge number of parameters ("telescoping constructor" anti-pattern) and letting the same construction process produce different configurations.

```ts
class HttpRequest {
  constructor(
    public url: string,
    public method: string,
    public headers: Record<string, string>,
    public body?: string,
    public timeout?: number
  ) {}
}

class HttpRequestBuilder {
  private headers: Record<string, string> = {};
  private method = "GET";
  private body?: string;
  private timeout?: number;

  constructor(private url: string) {}

  setMethod(method: string): this { this.method = method; return this; }
  setHeader(key: string, value: string): this { this.headers[key] = value; return this; }
  setBody(body: string): this { this.body = body; return this; }
  setTimeout(ms: number): this { this.timeout = ms; return this; }

  build(): HttpRequest {
    return new HttpRequest(this.url, this.method, this.headers, this.body, this.timeout);
  }
}

const request = new HttpRequestBuilder("/api/users")
  .setMethod("POST")
  .setHeader("Content-Type", "application/json")
  .setBody(JSON.stringify({ name: "Ana" }))
  .build();
```

### 38. Prototype — what problem does it solve?

**Problem it solves:** creates new objects by copying an existing instance (a "prototype") rather than constructing from scratch, useful when object creation is expensive (e.g. involves a database read or heavy computation) or when you need a copy with the same runtime type/state without knowing that type's constructor in advance.

```ts
interface Prototype<T> { clone(): T; }

class Sheep implements Prototype<Sheep> {
  constructor(public name: string, public weight: number, public breed: string) {}
  clone(): Sheep {
    return new Sheep(this.name, this.weight, this.breed); // or structuredClone(this) for deep copies
  }
}

const dolly = new Sheep("Dolly", 45, "Finn-Dorset");
const clone = dolly.clone();
clone.name = "Dolly's Clone";
// dolly is untouched — clone is an independent copy
```

### 39. What's the difference between Factory Method and Abstract Factory?

**Factory Method** creates **one** product via a single overridable method — the variation is which single class gets instantiated. **Abstract Factory** creates **families of related products** via multiple methods on one factory object — the variation is which entire consistent family (e.g. all-Windows or all-Mac UI widgets) gets used together. A useful mental model: Abstract Factory is often implemented as a collection of Factory Methods, one per product in the family.

---

## Structural Design Patterns

### 40. Adapter — what problem does it solve?

**Problem it solves:** converts the interface of an existing class into another interface that client code expects, letting incompatible interfaces work together without modifying either side — commonly used to integrate a third-party library or legacy code that doesn't match your app's expected interface.

```ts
// Third-party library with an interface you can't change
class LegacyPaymentGateway {
  makePayment(amountInCents: number): string { return `Paid ${amountInCents} cents`; }
}

// Your app's expected interface
interface PaymentProcessor { pay(amountInDollars: number): string; }

class PaymentGatewayAdapter implements PaymentProcessor {
  constructor(private legacyGateway: LegacyPaymentGateway) {}
  pay(amountInDollars: number): string {
    return this.legacyGateway.makePayment(Math.round(amountInDollars * 100));
  }
}

const processor: PaymentProcessor = new PaymentGatewayAdapter(new LegacyPaymentGateway());
processor.pay(19.99); // "Paid 1999 cents"
```

### 41. Bridge — what problem does it solve?

**Problem it solves:** decouples an abstraction from its implementation so the two can vary independently, avoiding a combinatorial explosion of subclasses when a class has two (or more) independent dimensions of variation (e.g. shape type × rendering API).

```ts
interface Renderer { renderCircle(radius: number): string; }
class VectorRenderer implements Renderer {
  renderCircle(radius: number) { return `Vector circle of radius ${radius}`; }
}
class RasterRenderer implements Renderer {
  renderCircle(radius: number) { return `Raster circle of radius ${radius}`; }
}

abstract class Shape {
  constructor(protected renderer: Renderer) {}
  abstract draw(): string;
}
class Circle extends Shape {
  constructor(renderer: Renderer, private radius: number) { super(renderer); }
  draw(): string { return this.renderer.renderCircle(this.radius); }
}
// Circle x Renderer vary independently — no CircleVector/CircleRaster subclass explosion needed
```

### 42. Composite — what problem does it solve?

**Problem it solves:** lets you treat individual objects and compositions of objects uniformly, so client code doesn't need to distinguish between a single item and a group of items — ideal for tree structures (file systems, UI component trees, org charts).

```ts
interface FileSystemNode { getSize(): number; }

class File implements FileSystemNode {
  constructor(private size: number) {}
  getSize(): number { return this.size; }
}

class Directory implements FileSystemNode {
  private children: FileSystemNode[] = [];
  add(node: FileSystemNode): void { this.children.push(node); }
  getSize(): number {
    return this.children.reduce((total, child) => total + child.getSize(), 0);
  }
}

const root = new Directory();
root.add(new File(100));
const subdir = new Directory();
subdir.add(new File(200));
root.add(subdir);
console.log(root.getSize()); // 300 — File and Directory are used identically via FileSystemNode
```

### 43. Decorator — what problem does it solve?

**Problem it solves:** attaches additional behavior to an individual object dynamically, without modifying its class or affecting other instances of the same class — an alternative to subclassing for extending behavior, especially when combinations of behaviors would otherwise require a subclass per combination.

```ts
interface Coffee { cost(): number; description(): string; }

class SimpleCoffee implements Coffee {
  cost(): number { return 2; }
  description(): string { return "Coffee"; }
}

abstract class CoffeeDecorator implements Coffee {
  constructor(protected coffee: Coffee) {}
  cost(): number { return this.coffee.cost(); }
  description(): string { return this.coffee.description(); }
}
class MilkDecorator extends CoffeeDecorator {
  cost(): number { return this.coffee.cost() + 0.5; }
  description(): string { return `${this.coffee.description()}, Milk`; }
}
class SugarDecorator extends CoffeeDecorator {
  cost(): number { return this.coffee.cost() + 0.2; }
  description(): string { return `${this.coffee.description()}, Sugar`; }
}

const order = new SugarDecorator(new MilkDecorator(new SimpleCoffee()));
console.log(order.description(), order.cost()); // "Coffee, Milk, Sugar" 2.7
```

### 44. Facade — what problem does it solve?

**Problem it solves:** provides a simplified, unified interface to a complex subsystem of multiple classes, so client code doesn't need to understand or directly coordinate every part of that subsystem.

```ts
class CPU { boot() { console.log("CPU booting"); } }
class Memory { load() { console.log("Memory loading"); } }
class HardDrive { read() { console.log("Disk reading"); } }

class ComputerFacade {
  private cpu = new CPU();
  private memory = new Memory();
  private hardDrive = new HardDrive();

  start(): void { // one method hides three subsystem calls and their ordering
    this.cpu.boot();
    this.memory.load();
    this.hardDrive.read();
  }
}

new ComputerFacade().start(); // caller doesn't need to know CPU/Memory/HardDrive exist
```

### 45. Flyweight — what problem does it solve?

**Problem it solves:** minimizes memory usage when creating a huge number of similar objects by sharing common ("intrinsic") state across instances, while keeping only the unique ("extrinsic") state per object — useful for things like rendering thousands of trees in a game, or characters in a text editor, where most of the data is identical across instances.

```ts
class TreeType { // intrinsic, shared state
  constructor(public name: string, public color: string, public texture: string) {}
  draw(x: number, y: number): string {
    return `Drawing ${this.name} (${this.color}) at (${x}, ${y})`;
  }
}

class TreeFactory {
  private static treeTypes = new Map<string, TreeType>();
  static getTreeType(name: string, color: string, texture: string): TreeType {
    const key = `${name}-${color}-${texture}`;
    if (!this.treeTypes.has(key)) {
      this.treeTypes.set(key, new TreeType(name, color, texture)); // created once, reused
    }
    return this.treeTypes.get(key)!;
  }
}

class Tree { // extrinsic state: just a position, tiny per-instance footprint
  constructor(private x: number, private y: number, private type: TreeType) {}
  draw(): string { return this.type.draw(this.x, this.y); }
}
// 10,000 oak trees share ONE TreeType instance instead of 10,000 copies of name/color/texture
```

### 46. Proxy — what problem does it solve?

**Problem it solves:** provides a stand-in/placeholder for another object to control access to it — adding behavior like lazy initialization, access control, caching, or logging without the client knowing it's not talking to the real object directly.

```ts
interface Image { display(): void; }

class RealImage implements Image {
  constructor(private filename: string) { this.loadFromDisk(); }
  private loadFromDisk() { console.log(`Loading ${this.filename} (expensive!)`); }
  display() { console.log(`Displaying ${this.filename}`); }
}

class ProxyImage implements Image {
  private realImage: RealImage | null = null;
  constructor(private filename: string) {}
  display(): void {
    if (!this.realImage) {
      this.realImage = new RealImage(this.filename); // lazy — only loads when actually displayed
    }
    this.realImage.display();
  }
}

const image = new ProxyImage("photo.jpg"); // no disk load yet
image.display(); // loads now, then displays
```

### 47. What's the difference between Decorator and Proxy (both wrap an object)?

Both wrap another object behind the same interface, but for different reasons: **Decorator** adds *new behavior/responsibility* on top of the wrapped object, and expects the wrapping to be stacked (multiple decorators combined). **Proxy** controls *access* to the wrapped object — the interface stays behaviorally the same from the caller's perspective, just mediated (lazy-loaded, access-checked, cached). A rule of thumb: if you're adding features, it's a Decorator; if you're controlling/guarding access to something that already does the job, it's a Proxy.

---

## Behavioral Design Patterns

### 48. Chain of Responsibility — what problem does it solve?

**Problem it solves:** passes a request along a chain of potential handlers until one handles it, decoupling the sender from knowing which specific handler will process it — useful for request pipelines like middleware, validation chains, or approval workflows with escalating authority levels.

```ts
abstract class Approver {
  protected next?: Approver;
  setNext(next: Approver): Approver { this.next = next; return next; }
  abstract approve(amount: number): string;
}

class Manager extends Approver {
  approve(amount: number): string {
    if (amount <= 1000) return "Approved by Manager";
    return this.next?.approve(amount) ?? "No one could approve this";
  }
}
class Director extends Approver {
  approve(amount: number): string {
    if (amount <= 10000) return "Approved by Director";
    return this.next?.approve(amount) ?? "No one could approve this";
  }
}

const manager = new Manager();
const director = new Director();
manager.setNext(director);
console.log(manager.approve(5000)); // "Approved by Director" — Manager passed it along
```

### 49. Command — what problem does it solve?

**Problem it solves:** encapsulates a request/action as an object, letting you parameterize code with different requests, queue or log them, and support undo/redo — decouples the object that invokes an action from the object that knows how to perform it.

```ts
interface Command { execute(): void; undo(): void; }

class Light {
  on() { console.log("Light on"); }
  off() { console.log("Light off"); }
}
class LightOnCommand implements Command {
  constructor(private light: Light) {}
  execute() { this.light.on(); }
  undo() { this.light.off(); }
}

class RemoteControl {
  private history: Command[] = [];
  press(command: Command): void { command.execute(); this.history.push(command); }
  undoLast(): void { this.history.pop()?.undo(); }
}

const remote = new RemoteControl();
remote.press(new LightOnCommand(new Light())); // "Light on"
remote.undoLast(); // "Light off"
```

### 50. Iterator — what problem does it solve?

**Problem it solves:** provides a way to access elements of a collection sequentially without exposing its underlying representation (array, tree, linked list) — the consumer just calls `next()` without needing to know how the collection is structured internally.

```ts
class Range implements Iterable<number> {
  constructor(private start: number, private end: number) {}
  [Symbol.iterator](): Iterator<number> {
    let current = this.start;
    const end = this.end;
    return {
      next(): IteratorResult<number> {
        return current < end
          ? { value: current++, done: false }
          : { value: undefined, done: true };
      },
    };
  }
}

for (const n of new Range(1, 4)) console.log(n); // 1, 2, 3 — consumer never sees internal state
```

TypeScript's `for...of` and the `Symbol.iterator` protocol are a built-in implementation of this pattern.

### 51. Mediator — what problem does it solve?

**Problem it solves:** centralizes communication between a set of objects through a mediator object instead of having them reference each other directly, reducing many-to-many dependencies down to many-to-one — common in chat rooms, UI form validation (fields don't talk to each other directly), and air-traffic-control-style coordination.

```ts
class User {
  constructor(private name: string, private room: ConcreteChatRoom) {}
  send(message: string) { this.room.send(message, this); }
  receive(message: string, fromName: string) { console.log(`${fromName} to ${this.name}: ${message}`); }
  getName() { return this.name; }
}

class ConcreteChatRoom {
  private users: User[] = [];
  join(user: User) { this.users.push(user); }
  send(message: string, from: User) {
    this.users.filter(u => u !== from).forEach(u => u.receive(message, from.getName()));
  }
}
// Users never hold references to each other — all traffic routes through ConcreteChatRoom
```

### 52. Memento — what problem does it solve?

**Problem it solves:** captures and externalizes an object's internal state so it can be restored later (undo/rollback), without violating encapsulation by exposing that state's implementation details to the code doing the saving.

```ts
class EditorMemento {
  constructor(private readonly content: string) {}
  getContent(): string { return this.content; }
}

class Editor {
  private content = "";
  type(text: string): void { this.content += text; }
  save(): EditorMemento { return new EditorMemento(this.content); } // snapshot
  restore(memento: EditorMemento): void { this.content = memento.getContent(); }
  getContent(): string { return this.content; }
}

const editor = new Editor();
editor.type("Hello");
const checkpoint = editor.save();
editor.type(", world (typo!)");
editor.restore(checkpoint);
console.log(editor.getContent()); // "Hello"
```

### 53. Observer — what problem does it solve?

**Problem it solves:** defines a one-to-many dependency between objects so that when one object (the subject) changes state, all its dependents (observers) are notified and updated automatically — the foundation of event systems, reactive UI frameworks, and pub/sub.

```ts
interface Observer { update(temperature: number): void; }

class WeatherStation {
  private observers: Observer[] = [];
  subscribe(observer: Observer): void { this.observers.push(observer); }
  setTemperature(temp: number): void {
    this.observers.forEach(o => o.update(temp)); // subject doesn't know what observers do with it
  }
}

class PhoneDisplay implements Observer {
  update(temperature: number): void { console.log(`Phone: ${temperature}°C`); }
}

const station = new WeatherStation();
station.subscribe(new PhoneDisplay());
station.setTemperature(25); // "Phone: 25°C"
```

### 54. State — what problem does it solve?

**Problem it solves:** lets an object alter its behavior when its internal state changes, by delegating state-specific behavior to separate state objects instead of a large `if/switch` on a status field scattered across the class — the object appears to change its class at runtime.

```ts
interface OrderState {
  next(order: Order): void;
  describe(): string;
}
class PendingState implements OrderState {
  next(order: Order) { order.setState(new ShippedState()); }
  describe() { return "Pending"; }
}
class ShippedState implements OrderState {
  next(order: Order) { order.setState(new DeliveredState()); }
  describe() { return "Shipped"; }
}
class DeliveredState implements OrderState {
  next(order: Order) { /* terminal state — no-op */ }
  describe() { return "Delivered"; }
}

class Order {
  private state: OrderState = new PendingState();
  setState(state: OrderState) { this.state = state; }
  advance() { this.state.next(this); }
  describe() { return this.state.describe(); }
}

const order = new Order();
order.advance(); // Pending -> Shipped
console.log(order.describe()); // "Shipped"
```

### 55. Strategy — what problem does it solve?

**Problem it solves:** defines a family of interchangeable algorithms, encapsulates each one, and makes them swappable at runtime — replaces a conditional that picks behavior by type with polymorphism, directly supporting OCP (Q20, Q26).

```ts
interface DiscountStrategy { apply(price: number): number; }
class NoDiscount implements DiscountStrategy { apply(price: number) { return price; } }
class PercentageDiscount implements DiscountStrategy {
  constructor(private percent: number) {}
  apply(price: number) { return price * (1 - this.percent / 100); }
}
class FlatDiscount implements DiscountStrategy {
  constructor(private amount: number) {}
  apply(price: number) { return Math.max(0, price - this.amount); }
}

class ShoppingCart {
  constructor(private strategy: DiscountStrategy) {}
  checkout(price: number): number { return this.strategy.apply(price); }
}

console.log(new ShoppingCart(new PercentageDiscount(10)).checkout(100)); // 90
```

### 56. Template Method — what problem does it solve?

**Problem it solves:** defines the skeleton of an algorithm in a base class method, deferring specific steps to subclasses — lets subclasses redefine *parts* of an algorithm without changing its overall structure/sequence.

```ts
abstract class DataProcessor {
  process(): void { // the "template" — fixed sequence
    this.readData();
    this.transformData();
    this.saveData();
  }
  protected abstract readData(): void;
  protected abstract transformData(): void;
  protected saveData(): void { console.log("Saving to default storage"); } // has a default
}

class CsvProcessor extends DataProcessor {
  protected readData() { console.log("Reading CSV"); }
  protected transformData() { console.log("Parsing CSV rows"); }
  // saveData() not overridden — uses the default
}
```

### 57. Visitor — what problem does it solve?

**Problem it solves:** lets you add new operations to a group of related classes without modifying those classes, by moving the operation into a separate "visitor" object and having each element accept the visitor ("double dispatch") — useful when a class hierarchy is stable but the operations performed on it grow frequently.

```ts
interface Visitor {
  visitCircle(c: Circle): void;
  visitSquare(s: Square): void;
}
interface Shape { accept(visitor: Visitor): void; }

class Circle implements Shape {
  constructor(public radius: number) {}
  accept(visitor: Visitor) { visitor.visitCircle(this); }
}
class Square implements Shape {
  constructor(public side: number) {}
  accept(visitor: Visitor) { visitor.visitSquare(this); }
}

class AreaVisitor implements Visitor { // a new operation, added without touching Circle/Square
  visitCircle(c: Circle) { console.log(Math.PI * c.radius ** 2); }
  visitSquare(s: Square) { console.log(s.side ** 2); }
}

const shapes: Shape[] = [new Circle(3), new Square(4)];
shapes.forEach(s => s.accept(new AreaVisitor()));
```

### 58. What's the difference between Strategy and State (both swap out behavior via composition)?

Both delegate behavior to an interchangeable object and look structurally similar, but the intent differs: **Strategy** — the client explicitly chooses and injects the algorithm, and the strategies are typically unaware of each other (e.g. you decide up front to use `PercentageDiscount`). **State** — the state objects themselves control transitions to other states, and the object being modified changes behavior automatically as its internal state evolves, often without the client choosing anything (Q54's `PendingState.next()` decides the next state). Rule of thumb: if the client picks the behavior, it's Strategy; if the object's own lifecycle picks the behavior, it's State.

---

## KISS, DRY & YAGNI

### 59. What does KISS mean, and why does complexity creep in despite it?

KISS = "Keep It Simple, Stupid" — prefer the simplest design that solves the problem correctly over a more elaborate one, because complexity is the primary source of bugs and slows every future change. Complexity creeps in gradually rather than all at once: each individual abstraction, configuration option, or edge case handled "just in case" seems justified on its own, but they compound — no single commit looks like it violates KISS, yet the system as a whole becomes hard to hold in your head. Fighting this requires periodically asking "what can be deleted?", not just "what should be added?"

### 60. What does DRY mean, and what's the "wrong abstraction" trap of over-applying it?

DRY = "Don't Repeat Yourself" — every piece of knowledge/logic should have a single, authoritative representation in the system, so a change in a business rule requires editing it in exactly one place instead of hunting down every copy. The trap: DRY is about **knowledge**, not just **text** — two pieces of code that look similar today but represent unrelated concerns that happen to coincide will diverge over time. Merging them prematurely into one shared abstraction (because "this is basically the same code") creates a false coupling — a change to serve one caller starts requiring a conditional branch or parameter that breaks the abstraction's clarity for the other caller. Sandi Metz's guidance is widely cited here: "duplication is far cheaper than the wrong abstraction."

### 61. What does YAGNI mean, and how does it interact with SOLID?

YAGNI = "You Aren't Gonna Need It" — don't build functionality/flexibility based on speculation about future requirements; build for what's actually needed now. It creates tension with SOLID (especially OCP and DIP), which can be read as "always design for extensibility" — YAGNI is the counterbalance: apply OCP/DIP's abstractions when there's a concrete, current need to vary behavior (a second real implementation, an actual planned integration), not preemptively for a hypothetical future one. An interface with exactly one implementation "in case we need a second one later" is a common YAGNI violation dressed up as good OOP design.

### 62. How do KISS, DRY, and YAGNI sometimes conflict with each other, and how do you resolve the tension?

DRY can push toward more abstraction (extract the shared logic into one place); KISS can push toward less abstraction (don't add an extra layer/interface if inlining is simpler to read); YAGNI restrains both from anticipating needs that don't exist yet. E.g. after noticing the same 4 lines duplicated in two places, DRY says "extract a function"; KISS asks whether that extraction actually reduces complexity or just adds indirection for a trivial snippet; YAGNI asks whether you're generalizing the extracted function for a third caller that doesn't exist yet. In practice: duplicate once without concern, consider extracting on the second or third duplication (the "rule of three"), and keep the extracted abstraction as narrow as the actual callers require — resist adding parameters/options for imagined future callers.

### 63. Give an example of over-engineering that violates YAGNI while trying to follow SOLID.

Building a full plugin architecture — an abstract `PaymentProvider` interface, an abstract factory to construct providers, a strategy for provider selection, and a config-driven provider registry — for an app that only ever accepts payments through Stripe with no concrete plan to add another provider. Every SOLID box is technically checked (OCP: easy to add providers; DIP: depends on the interface, not Stripe directly), but the abstraction has a cost (more files, more indirection, harder onboarding) paid today against a benefit that may never materialize. The YAGNI-respecting version: call the Stripe SDK directly, and introduce the interface/factory *when* a second real provider is actually being integrated — at that point you have two concrete cases to design the abstraction against, which usually produces a better interface than guessing upfront.

---

## Object Calisthenics

### 64. What is Object Calisthenics, and why does it exist?

Object Calisthenics is a set of nine strict coding rules proposed by Jeff Bay (in *The ThoughtWorks Anthology*, 2008), designed as a deliberate practice exercise — like calisthenics for the body — to force better object-oriented habits by making familiar shortcuts (`else` branches, raw primitives, getters/setters) temporarily unavailable. The rules aren't meant as permanent production law; the point is that following all nine strictly on a small kata surfaces design smells (primitive obsession, Feature Envy, God classes) you'd otherwise miss, because breaking a habit is the fastest way to notice you have it.

### 65. Rule 1 — Only one level of indentation per method. What problem does it solve?

Deeply nested loops/conditionals are hard to read because the reader has to hold multiple levels of context in their head at once. Capping a method at one level of indentation forces nested logic out into well-named helper methods, and each method ends up describing one clear step.

```ts
// Violation: two levels of indentation
function printBoard(board: string[][]): void {
  for (const row of board) {
    for (const cell of row) { // second level
      console.log(cell);
    }
  }
}

// Fixed: extract the inner loop into its own method
function printBoard2(board: string[][]): void {
  for (const row of board) printRow(row);
}
function printRow(row: string[]): void {
  for (const cell of row) console.log(cell);
}
```

### 66. Rule 2 — Don't use the ELSE keyword. What problem does it solve?

An `else` branch is often a sign a method is making too broad a decision. Replacing it with a guard clause (early return) or polymorphism makes each path explicit and independently readable, and tends to flatten nested conditionals as a side effect.

```ts
// Violation
function login(user: { isActive: boolean }): string {
  if (user.isActive) {
    return "Welcome";
  } else {
    return "Account disabled";
  }
}

// Fixed: guard clause
function login2(user: { isActive: boolean }): string {
  if (!user.isActive) return "Account disabled";
  return "Welcome";
}
```

### 67. Rule 3 — Wrap all primitives and strings. What problem does it solve?

"Primitive obsession": using a raw `string`/`number` for a domain concept (email, money, phone number) scatters that concept's validation and behavior across every place it's used, and the type system can't stop you from passing an email where a name is expected — both parameters are just `string`.

```ts
// Violation: nothing stops swapped arguments from compiling
function sendEmail(to: string, subject: string): void { /* ... */ }
sendEmail(subjectText, emailAddress); // compiles fine, wrong at runtime

// Fixed: wrap the concept in its own small type
class Email {
  constructor(private readonly value: string) {
    if (!value.includes("@")) throw new Error("Invalid email");
  }
  toString() { return this.value; }
}
function sendEmail2(to: Email, subject: string): void { /* ... */ }
```

### 68. Rule 4 — First class collections. What problem does it solve?

Exposing a raw array/collection as a public field lets any caller mutate it in ways that bypass the owning class's invariants (push duplicates, exceed a capacity, remove required entries). Wrapping the collection in its own class centralizes the rules for what can be added, removed, or derived from it.

```ts
// Violation: any caller can push directly, bypassing all rules
class Team {
  members: string[] = [];
}

// Fixed: the collection is a first-class object that owns its own rules
class Roster {
  private members: string[] = [];
  add(name: string): void {
    if (this.members.length >= 11) throw new Error("Roster full");
    this.members.push(name);
  }
  get count(): number { return this.members.length; }
}
```

### 69. Rule 5 — One dot per line (Law of Demeter). What problem does it solve?

Chaining through multiple objects (`order.getCustomer().getAddress().getCity()`) couples the caller to the internal structure of every intermediate object — a refactor anywhere in that chain breaks the caller. The Law of Demeter's guidance: "talk to your immediate friends, not to strangers."

```ts
// Violation: reaches through Order -> Customer -> city
function printCity(order: { getCustomer(): { getAddress(): { getCity(): string } } }): void {
  console.log(order.getCustomer().getAddress().getCity());
}

// Fixed: Order exposes only what its callers actually need
class Order {
  constructor(private customer: { getCity(): string }) {}
  getCustomerCity(): string { return this.customer.getCity(); }
}
function printCity2(order: Order): void {
  console.log(order.getCustomerCity());
}
```

### 70. Rule 6 — Don't abbreviate. What problem does it solve?

Abbreviated names (`calc`, `mgr`, `usrRepo`) save the author a few keystrokes but cost every future reader time decoding intent, and the meaning is rarely obvious without surrounding context. A name should be understandable on its own: `calculateTotal` instead of `calcTtl`, `userRepository` instead of `usrRepo`.

### 71. Rule 7 — Keep all entities small. What problem does it solve?

Long classes, methods, and files are harder to hold in your head and more likely to have quietly accumulated multiple responsibilities (an SRP violation, Q19). Jeff Bay's original guideline was concrete but arbitrary — no class over ~50 lines, no package over ~10 files — the exact numbers matter less than the discipline of splitting a unit before it grows unwieldy rather than after.

### 72. Rule 8 — No classes with more than two instance variables. What problem does it solve?

The most extreme and most debated rule: capping instance variables at two forces a class toward a single, tightly-scoped responsibility instead of quietly becoming a bag of loosely related fields. Almost no team enforces the literal number two in production code, but the underlying prompt is useful — a class with eight instance variables is worth asking "is this really one cohesive class, or several glued together?" (the same smell an Extract Class refactor addresses).

### 73. Rule 9 — No getters/setters/properties. What problem does it solve?

Exposing a raw getter/setter for every field defeats encapsulation (Q3) — it just relocates the class's decision-making to whoever calls the getter, instead of keeping behavior next to the data it operates on. This is the "Tell, Don't Ask" principle: tell an object what to do and let it decide how, using its own state internally, rather than asking for its state and deciding on its behalf.

```ts
// Violation: "Ask" — caller pulls state out and makes the decision itself
class Account {
  private balance: number;
  constructor(balance: number) { this.balance = balance; }
  getBalance(): number { return this.balance; }
  setBalance(b: number): void { this.balance = b; }
}
function withdraw(account: Account, amount: number) {
  if (account.getBalance() >= amount) {
    account.setBalance(account.getBalance() - amount);
  }
}

// Fixed: "Tell" — the object owns the decision and the mutation
class Account2 {
  private balance: number;
  constructor(balance: number) { this.balance = balance; }
  withdraw(amount: number): void {
    if (this.balance < amount) throw new Error("Insufficient funds");
    this.balance -= amount;
  }
}
```

### 74. Are the nine rules meant to be followed literally in production code?

No — Jeff Bay frames them as a training exercise, not a permanent style guide; several rules (no getters/setters, max two instance variables) are intentionally too extreme to apply everywhere without cost. What an interviewer is actually probing for is whether you understand *why* each rule exists — which design smell it counters — and can judge when a relaxed version is worth applying versus when it's overkill. "Wrap primitives" (Rule 3) is broadly good practice for domain concepts in real code; "max two instance variables" (Rule 8) is rarely enforced literally but is a useful prompt to reconsider a bloated class.

---

## Must-Know Questions Checklist

### 1. The four pillars of OOP, with a concrete example of each

### 2. Composition over inheritance — why, and what problem it prevents

### 3. Abstract class vs interface — when to use which

### 4. All five SOLID principles, each with a one-sentence definition and a violation example

### 5. The Liskov Substitution Principle's Rectangle/Square example

### 6. Dependency Inversion vs Dependency Injection

### 7. The three GoF pattern categories, and which patterns belong to each

### 8. Singleton — what it solves, and why it's controversial

### 9. Factory Method vs Abstract Factory

### 10. Decorator vs Proxy — both wrap an object, but for different reasons

### 11. Observer pattern, and how it underlies pub/sub and reactive UI

### 12. Strategy vs State — who decides the behavior change

### 13. KISS, DRY, and YAGNI — definitions and how they can conflict

### 14. The "wrong abstraction" trap when applying DRY

### 15. A concrete example of over-engineering that violates YAGNI

### 16. Object Calisthenics' nine rules, and the design smell each one counters

### 17. "Tell, Don't Ask" (Rule 9) and why it's really about encapsulation

### 18. Why the rules are a training exercise, not a literal production checklist
