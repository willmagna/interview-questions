# PHP — Interview Q&A

> Every concept a recruiter/technical interviewer can ask about PHP, for a Senior Full-Stack role: the core language and type system, modern PHP 8.x features, OOP specifics, namespaces/autoloading/Composer, PDO/database access, Laravel & Symfony essentials, testing, and security. Pair with `oop_solid_design_patterns.md` for language-agnostic OOP/SOLID/design-pattern questions and `system_design.md` for architecture-level questions.

---

## Index

- [Github repositories](#github-repositories)
- [PHP Fundamentals & Types](#php-fundamentals--types) (Q1–14)
- [Arrays & Strings](#arrays--strings) (Q15–24)
- [Functions & Closures](#functions--closures) (Q25–32)
- [Object-Oriented PHP](#object-oriented-php) (Q33–50)
- [Error & Exception Handling](#error--exception-handling) (Q51–57)
- [Namespaces, Autoloading & Composer](#namespaces-autoloading--composer) (Q58–63)
- [Modern PHP Features](#modern-php-features) (Q64–75)
- [Database Access & PDO](#database-access--pdo) (Q76–82)
- [Laravel & Symfony Essentials](#laravel--symfony-essentials) (Q83–90)
- [Testing with PHPUnit](#testing-with-phpunit) (Q91–95)
- [Security](#security) (Q96–102)
- [Performance & Internals](#performance--internals) (Q103–107)
- [Must-Know Questions Checklist](#must-know-questions-checklist)

---

## Github repositories

### PHP

- https://github.com/Devinterview-io/php-interview-questions
- https://github.com/ziadoz/awesome-php

### Laravel

- https://github.com/Devinterview-io/laravel-interview-questions

---

## PHP Fundamentals & Types

### 1. What is PHP, and what makes it different from client-side languages like JavaScript?

PHP is a server-side scripting language executed on the web server before the response is sent to the browser — the client only ever receives the resulting HTML/JSON/etc., never the PHP source. Unlike JavaScript, which historically ran in the browser (and now optionally on servers via Node), PHP was designed from the start for generating dynamic web pages: it starts fresh on each request by default (no persistent process holding state between requests, unlike a long-running Node server), which simplifies reasoning about memory leaks but means state must be externalized (sessions, databases, caches) between requests.

### 2. What are PHP's primitive data types?

Scalar types: `bool`, `int`, `float` (aka `double`), `string`. Compound types: `array`, `object`, `callable`, `iterable`. Special types: `resource` (a handle to an external resource like a file or DB connection) and `null`. Unlike many statically typed languages, variables aren't declared with a type — PHP is dynamically typed, though type declarations (Q30) can be added to function signatures and properties since PHP 7.

### 3. What's the difference between `==` and `===`?

`==` (loose equality) compares values after type coercion — `"5" == 5` is `true` because the string is converted to an int first. `===` (strict equality) compares both value and type with no coercion — `"5" === 5` is `false`. Loose comparison has produced enough surprising bugs (e.g. `"abc" == 0` was `true` before PHP 8) that `===` is the safer default; PHP 8 changed non-numeric string-to-number comparisons specifically to reduce this class of bug.

```php
var_dump("5" == 5);     // true
var_dump("5" === 5);    // false
var_dump("abc" == 0);   // PHP 7: true (bug-prone!) / PHP 8: false (fixed)
var_dump(0 == "0");     // true (both are numeric)
var_dump(0 == "");      // PHP 7: true / PHP 8: false
```

### 4. What is "type juggling", and how does PHP decide how to coerce types?

Type juggling is PHP's automatic conversion of a value's type based on context — e.g. in `"5" + 3`, the string `"5"` is juggled to an int for the arithmetic operator, producing `8`. The rules depend on the operator: arithmetic operators coerce toward numbers, string concatenation (`.`) coerces toward strings, boolean contexts (`if`, `!!`) coerce toward `bool`. PHP 8 tightened many of these rules — a non-numeric string used in arithmetic now throws a `TypeError` instead of silently becoming `0`.

### 5. What values are "falsy" in PHP?

`false`, `0`, `0.0`, `"0"` (the literal string zero — but not `"0.0"` or `"false"`), `""` (empty string), `[]` (empty array), and `null`. Every other value, including `"0.0"` and non-empty strings like `"false"`, is truthy. This `"0"` special case is a common gotcha — e.g. checking a stringified count with `if ($count)` treats the string `"0"` as false, but `"00"` as true.

### 6. What's the difference between `include`, `require`, `include_once`, and `require_once`?

`include` and `require` both import and execute another PHP file at that point; the difference is failure behavior — a missing file with `include` emits a warning and continues execution, while `require` emits a fatal error and halts the script. The `_once` variants track which files have already been included and skip re-including them, preventing redeclaration errors (e.g. "Cannot redeclare function/class") when a file might be pulled in from multiple paths. In modern PHP, autoloading (Q59) has mostly replaced manual `require`/`include` for class loading, but they're still used for config files, bootstrap scripts, and view templates.

### 7. What is variable scope in PHP, and how do global variables interact with functions?

By default, variables defined outside a function are not visible inside it — each function has its own local scope, unlike JavaScript's closures over enclosing scope by default. To access an outer variable inside a function you must explicitly import it with the `global` keyword or pass it as a parameter:

```php
$counter = 0;
function increment() {
    global $counter;
    $counter++;
}
increment();
echo $counter; // 1
```

Relying on `global` is generally discouraged (it's implicit, hard-to-trace coupling) — passing values as parameters or using classes/closures is preferred.

### 8. What are PHP superglobals?

Built-in arrays automatically available in every scope without needing `global`: `$_GET`, `$_POST`, `$_SERVER`, `$_SESSION`, `$_COOKIE`, `$_FILES`, `$_ENV`, `$_REQUEST` (merges GET/POST/COOKIE), and `$GLOBALS` (an array of all global-scope variables). They're the primary way PHP exposes request data — e.g. `$_POST['email']` reads a submitted form field. Modern frameworks typically wrap these in a Request object rather than reading superglobals directly, to make code testable without a real HTTP request.

### 9. What's the difference between passing by value and passing by reference?

By default, PHP passes arguments to functions **by value** — the function receives a copy, and mutations inside the function don't affect the caller's variable. Prefixing a parameter with `&` passes **by reference** — the function operates on the original variable directly.

```php
function incrementByValue($n) { $n++; }
function incrementByReference(&$n) { $n++; }

$a = 5;
incrementByValue($a);
echo $a; // 5 — unchanged

$b = 5;
incrementByReference($b);
echo $b; // 6 — changed
```

Note: objects and resources are always passed as a copy of the *handle*, not the object itself — mutating an object's properties inside a function affects the original object even without `&`, but reassigning the parameter to a brand-new object does not.

### 10. What's the difference between `isset()`, `empty()`, and `is_null()`?

`isset($var)` returns `true` if the variable exists and is not `null` (false for an unset variable or one explicitly set to `null`). `empty($var)` returns `true` if the variable is unset, or set to a falsy value (Q5) — it's a shorthand for `!isset($var) || !$var` that also avoids a notice on undefined variables. `is_null($var)` checks specifically for `null`, but unlike `isset`, it requires `$var` to already exist — so `isset()` is the safer check before accessing a possibly-undefined array key or property.

### 11. What is the null coalescing operator (`??`), and how does it differ from `isset()`?

`$a ?? $b` returns `$a` if it exists and is not `null`, otherwise `$b` — it's shorthand for `isset($a) ? $a : $b` but safe against undefined-variable notices either way. It's most commonly used for default values from arrays/config: `$name = $_GET['name'] ?? 'Guest';`. PHP 7.4+ also added the null coalescing *assignment* operator `??=`: `$name ??= 'Guest';` assigns only if `$name` is currently unset or `null`.

### 12. What's the difference between `.` (concatenation) and `,` (comma) in `echo`?

`echo` can take a comma-separated list of expressions and print them all without the overhead of building one big concatenated string first — `echo $a, $b;` is marginally faster than `echo $a . $b;`. Functionally, though, `.` is an actual string concatenation *operator* usable anywhere an expression is expected (e.g. `$msg = "Hello, " . $name;`), while the comma form is exclusive to `echo`-like constructs.

### 13. What is the difference between `print`, `echo`, and `print_r`/`var_dump`?

`echo` and `print` both output a string — `echo` can take multiple comma-separated arguments and has no return value, while `print` takes exactly one argument and always returns `1` (making it usable inside expressions). Neither is a real function (no parentheses required), so both have negligible performance difference. `print_r()` and `var_dump()` are debugging aids for inspecting a variable's structure: `print_r()` gives a human-readable but type-agnostic view of arrays/objects, while `var_dump()` additionally shows each value's type and (for strings) length — more useful when you need to distinguish `"1"` from `1` or `true`.

### 14. What is the PHP compilation/execution model (Zend Engine, opcodes)?

PHP source is parsed and compiled into an intermediate bytecode-like representation called **opcodes** by the Zend Engine, which then interprets/executes those opcodes — conceptually similar to how the JVM or Python's CPython work, just without a persistent VM process by default. On every request without opcode caching, this compile step re-runs from scratch, which is why OPcache (Q103) — which caches the compiled opcodes in shared memory across requests — is one of the highest-leverage performance wins in a PHP deployment.

---

## Arrays & Strings

### 15. What's the difference between an indexed array and an associative array in PHP?

PHP has a single `array` type that can be used as either — an **indexed array** uses sequential integer keys (`[0, 1, 2, ...]` by default), while an **associative array** uses arbitrary keys (strings or non-sequential integers) as a key-value map. Under the hood both are the same "ordered hash map" data structure; the distinction is purely about which keys you choose to use, not a different underlying type as in some languages.

```php
$indexed = ["apple", "banana", "cherry"];   // keys 0, 1, 2
$assoc = ["a" => "apple", "b" => "banana"]; // string keys
```

### 16. How do you iterate over an array in PHP, and what does `foreach` guarantee?

`foreach ($array as $value)` or `foreach ($array as $key => $value)` iterates every element in **insertion order** (PHP arrays are ordered maps, unlike e.g. a plain hash set) — this ordering guarantee is relied on constantly in real code (e.g. rendering a list in the order it was built). Iterating by reference (`foreach ($array as &$value)`) lets you mutate elements in place, but the reference must be manually `unset()`'d afterward to avoid a classic bug where the last `&$value` reference lingers and corrupts a later loop over the same variable.

```php
$numbers = [1, 2, 3];
foreach ($numbers as &$n) { $n *= 2; }
unset($n); // important! otherwise $n stays bound to $numbers[2]
print_r($numbers); // [2, 4, 6]
```

### 17. What's the difference between `array_map`, `array_filter`, and `array_reduce`?

`array_map($fn, $array)` applies a callback to every element and returns a new array of the same length with transformed values. `array_filter($array, $fn)` keeps only elements for which the callback returns truthy, and preserves original keys (often followed by `array_values()` to reindex). `array_reduce($array, $fn, $initial)` folds the array down to a single accumulated value by repeatedly applying `$fn($carry, $item)`.

```php
$nums = [1, 2, 3, 4, 5];
$doubled = array_map(fn($n) => $n * 2, $nums);              // [2, 4, 6, 8, 10]
$evens = array_filter($nums, fn($n) => $n % 2 === 0);        // [1 => 2, 3 => 4] — keys preserved
$sum = array_reduce($nums, fn($carry, $n) => $carry + $n, 0); // 15
```

### 18. What's the difference between `array_merge()` and the `+` operator on arrays?

`array_merge($a, $b)` combines arrays, reindexing numeric keys and letting later arrays' string keys overwrite earlier ones. The `+` union operator instead keeps the **first** array's value for any key present in both, and preserves original keys (including numeric ones) rather than reindexing.

```php
$a = ["x" => 1, 0 => "a"];
$b = ["x" => 2, 0 => "b"];

print_r(array_merge($a, $b)); // ["x" => 2, 0 => "a", 1 => "b"] — numeric keys reindexed, string keys: b wins
print_r($a + $b);             // ["x" => 1, 0 => "a"] — a wins wherever keys collide, no reindexing
```

### 19. How does array destructuring (`list()`/`[]`) work in PHP?

PHP supports unpacking array elements into individual variables using either the `list()` construct or the shorthand `[]` syntax, including keyed destructuring since PHP 7.1:

```php
[$first, $second] = ["one", "two"];
["name" => $name, "age" => $age] = ["name" => "Ana", "age" => 30];

foreach ([[1, "a"], [2, "b"]] as [$id, $label]) {
    echo "$id: $label\n"; // destructure each row while iterating
}
```

### 20. What's the difference between `array_splice()` and `array_slice()`?

`array_slice($array, $offset, $length)` returns a new array containing the extracted portion, leaving the original array untouched. `array_splice($array, $offset, $length, $replacement)` **mutates** the original array in place — removing the specified range and optionally inserting replacement elements at that position — and returns the removed elements. `array_splice` is PHP's equivalent to JavaScript's `Array.prototype.splice`.

### 21. What are PHP's common string functions you should know for interviews?

`strlen()` (byte length — not multibyte-safe, use `mb_strlen()` for Unicode), `str_contains()`/`str_starts_with()`/`str_ends_with()` (PHP 8+, replacing `strpos() !== false` idioms), `substr()`, `str_replace()`, `explode()`/`implode()` (split/join, the string equivalents of `array_map` companions), `trim()`/`ltrim()`/`rtrim()`, `sprintf()`/`printf()` for formatted output, and `preg_match()`/`preg_replace()` for regex operations.

### 22. What's the difference between single-quoted and double-quoted strings?

Single-quoted strings are treated almost literally — no variable interpolation and only `\\` and `\'` are recognized as escape sequences. Double-quoted strings interpolate variables directly (`"Hello, $name"`) and interpret escape sequences like `\n`, `\t`, `\$`. Single quotes are marginally faster (no parsing needed) and are the safer default when a string contains no variables, since there's no risk of accidentally interpolating a `$` that was meant literally.

```php
$name = "Ana";
echo 'Hello, $name'; // Hello, $name (literal)
echo "Hello, $name"; // Hello, Ana (interpolated)
```

### 23. What is the spread operator (`...`) used for with arrays?

`...` unpacks an array's elements as individual arguments to a function call, or merges arrays inline during array literal construction (PHP 7.4+ for numeric keys, PHP 8.1+ for string keys too):

```php
function sum($a, $b, $c) { return $a + $b + $c; }
$nums = [1, 2, 3];
echo sum(...$nums); // 6 — spread into positional arguments

$defaults = ["color" => "red", "size" => "M"];
$overrides = ["size" => "L"];
$merged = [...$defaults, ...$overrides]; // ["color" => "red", "size" => "L"]
```

### 24. How do you sort arrays in PHP, and what's the difference between `sort()` and `asort()`?

`sort()` sorts by value and **reindexes** keys sequentially — use it for plain indexed arrays where key identity doesn't matter. `asort()` sorts by value but **preserves** the original key-value association — necessary for associative arrays where you need to know which key a value came from after sorting. `ksort()` sorts by key instead of value. All of these mutate the array in place and return a boolean, unlike `array_map`-style functions that return a new array — a common interview trip-up.

---

## Functions & Closures

### 25. What are default parameter values and variadic functions in PHP?

Default values let a parameter be omitted by the caller, falling back to a specified default: `function greet($name = "Guest") {...}`. Variadic functions accept an arbitrary number of trailing arguments collected into an array using `...`:

```php
function sum(...$numbers) {
    return array_sum($numbers);
}
sum(1, 2, 3, 4); // 10 — collected into $numbers = [1,2,3,4]
```

### 26. What is a closure in PHP, and how does `use` work?

A closure (`function() {}` or an arrow function `fn() =>`) is an anonymous function that can capture variables from its enclosing scope. Unlike JavaScript, where inner functions automatically close over outer variables, a traditional PHP closure must explicitly list which outer variables to capture via `use (...)` — and by default it captures them **by value** (a snapshot at closure-creation time), not by reference:

```php
$multiplier = 3;
$multiply = function($n) use ($multiplier) {
    return $n * $multiplier;
};
echo $multiply(5); // 15

$multiplier = 100; // changing this afterward does NOT affect $multiply — value was captured
echo $multiply(5); // still 15
```

Prefixing with `&` (`use (&$multiplier)`) captures by reference instead, so later changes are visible inside the closure.

### 27. What's the difference between a traditional closure and an arrow function (`fn`)?

Arrow functions (PHP 7.4+), `fn($x) => $x * 2`, automatically capture outer variables **by value** without needing an explicit `use()` clause — implicit, read-only capture of anything referenced in the body. They're limited to a single expression (no statement body, no explicit `return`). Traditional closures (`function($x) use ($y) {...}`) require explicit capture but support multi-statement bodies and by-reference capture — use arrow functions for short one-liners (common in `array_map`/`array_filter` callbacks) and traditional closures when you need more than one expression or reference capture.

### 28. What is a first-class callable in PHP 8.1+?

Syntax `strlen(...)` or `$object->method(...)` creates a `Closure` from any existing named function, static method, or instance method, replacing the older, less type-safe string/array callable syntax (`'strlen'`, `[$object, 'method']`):

```php
$upper = strtoupper(...); // first-class callable syntax (PHP 8.1+)
echo $upper("hello");     // HELLO
```

### 29. What's the difference between a named function, an anonymous function, and a static closure?

A **named function** is declared globally (or as a class method) and available by name. An **anonymous function**/closure is a value assigned to a variable or passed inline, with no name of its own. A **static closure** (`static function() {...}`) is an anonymous function that explicitly cannot be bound to `$this` — it can't be used as an object method context — which slightly reduces memory overhead by skipping the implicit `$this` binding machinery, useful for closures that are purely functional and never need object context.

### 30. What is type declaration (type hinting) for function parameters and return types?

PHP allows optional static-ish type declarations on parameters and return values, checked at runtime: `function add(int $a, int $b): int { return $a + $b; }`. Without `declare(strict_types=1)`, PHP applies type coercion to match the declared type (e.g. passing `"5"` to an `int` parameter silently converts it); with `strict_types=1` declared at the top of the file, mismatched scalar types throw a `TypeError` instead of being coerced — the closest PHP gets to statically enforced typing, though it's still checked at runtime, not compile time.

### 31. What does `declare(strict_types=1)` do, and why is it usually recommended?

Placed as the very first statement in a file, it disables PHP's automatic type coercion for that file's function calls, requiring exact type matches for scalar type declarations (int, float, string, bool) — passing a `string` where an `int` is declared throws a `TypeError` instead of silently coercing. It's recommended because implicit coercion is a common source of subtle bugs (Q3/Q4) that only surface at runtime with confusing values; strict typing turns those into an immediate, loud failure at the call site instead. It only affects the file it's declared in, not files that `require`/`include` it.

### 32. What are named arguments, and how do they interact with variadic parameters?

Named arguments (PHP 8.0+) let a caller specify arguments by parameter name rather than position: `greet(name: "Ana", greeting: "Hi")`, which is especially useful for functions with many optional parameters — you can skip earlier defaults instead of passing `null` placeholders positionally. Combined with a variadic parameter, extra named arguments beyond the declared ones are collected into an associative array:

```php
function configure(string $env, ...$options) {
    print_r($options);
}
configure(env: "prod", debug: false, timeout: 30);
// $options = ["debug" => false, "timeout" => 30]
```

---

## Object-Oriented PHP

### 33. How do you define a class in PHP, and what's the constructor syntax?

```php
class User {
    public string $name;
    private int $age;

    public function __construct(string $name, int $age) {
        $this->name = $name;
        $this->age = $age;
    }

    public function getAge(): int {
        return $this->age;
    }
}
$user = new User("Ana", 30);
```

PHP 8.0+ adds **constructor property promotion**, collapsing the declaration + assignment into the constructor signature itself:

```php
class User {
    public function __construct(
        public string $name,
        private int $age,
    ) {}
}
```

### 34. What are the visibility modifiers in PHP, and how do they compare to other OOP languages?

`public` (accessible from anywhere, the default if omitted), `protected` (accessible within the declaring class and subclasses), `private` (accessible only within the exact declaring class, not even subclasses) — functionally the same three-level model as Java/C#/TypeScript (see `oop_solid_design_patterns.md` Q12 for the general OOP concept).

### 35. What are PHP interfaces, and how do they differ from abstract classes?

An `interface` declares method signatures with no implementation, and a class can `implement` multiple interfaces (unlike single class inheritance via `extends`). An `abstract class` can mix implemented and unimplemented (`abstract`) methods, and a class can `extend` only one. Since PHP 8.0, interfaces can also declare constants. Use an interface for a pure contract shareable across unrelated classes; use an abstract class when subclasses share real behavior/state (the same trade-off discussed generally in `oop_solid_design_patterns.md` Q8).

```php
interface Payable {
    public function calculatePay(): float;
}
abstract class Employee implements Payable {
    public function __construct(protected string $name) {}
    public function describe(): string {
        return "{$this->name} earns {$this->calculatePay()}"; // shared implementation
    }
}
```

### 36. What are PHP traits, and what problem do they solve?

A `trait` is a mechanism for horizontal code reuse — a set of methods that can be "mixed into" multiple unrelated classes via `use`, working around PHP's single-inheritance restriction for sharing implementation (not just contracts, which interfaces already allow). Unlike a base class, a trait doesn't participate in `instanceof` checks or the inheritance hierarchy.

```php
trait Loggable {
    public function log(string $message): void {
        echo "[" . static::class . "] $message\n";
    }
}
class OrderService { use Loggable; }
class UserService { use Loggable; }
(new OrderService())->log("Order created"); // [OrderService] Order created
```

### 37. What happens when two traits used in the same class have a method name conflict?

PHP raises a fatal error unless the conflict is explicitly resolved using `insteadof` (pick one trait's method) and/or `as` (alias one method under a different name) in a `use { ... }` block:

```php
trait A { public function hello() { echo "A"; } }
trait B { public function hello() { echo "B"; } }

class C {
    use A, B {
        A::hello insteadof B;
        B::hello as helloFromB;
    }
}
(new C())->hello();      // A
(new C())->helloFromB(); // B
```

### 38. What are magic methods in PHP? Name a few and their purpose.

Magic methods (prefixed `__`) are hooks PHP calls automatically in specific situations: `__construct`/`__destruct` (object lifecycle), `__get`/`__set` (intercept access to undefined/inaccessible properties — useful for lazy loading or validation), `__call`/`__callStatic` (intercept calls to undefined methods — used heavily by ORMs and mocking frameworks), `__toString` (defines how an object converts to a string, e.g. in `echo $obj`), `__invoke` (lets an object be called like a function, `$obj()`), `__clone` (customizes behavior on `clone $obj`).

```php
class Money {
    public function __construct(private int $cents) {}
    public function __toString(): string {
        return number_format($this->cents / 100, 2);
    }
}
echo new Money(1050); // "10.50" — __toString invoked implicitly by string context
```

### 39. What is late static binding, and why does `self::` vs `static::` matter?

`self::` always refers to the class where the method is literally defined, resolved at compile time — it ignores which subclass actually called the method. `static::` (late static binding, PHP 5.3+) resolves to the class that was actually called at runtime, letting inherited static methods correctly reference the calling subclass instead of the base class.

```php
class Model {
    public static function create(): static {
        return new static(); // "static" -> the actual called class
    }
    public static function createSelf(): self {
        return new self(); // "self" -> always Model, even called via User::createSelf()
    }
}
class User extends Model {}

get_class(User::create());     // "User"  — late static binding
get_class(User::createSelf()); // "Model" — self:: ignores the actual subclass
```

This is the mechanism behind fluent ORM patterns like `User::create()` returning a `User`, not a base `Model`.

### 40. What is a readonly property (PHP 8.1+)?

A property declared `readonly` can be assigned exactly once, from within the declaring class's scope (typically the constructor) — any later assignment attempt, even from inside the class, throws an `Error`. It's PHP's built-in mechanism for immutable value objects, avoiding the older convention of a private property plus a getter with no setter.

```php
class Point {
    public function __construct(
        public readonly float $x,
        public readonly float $y,
    ) {}
}
$p = new Point(1.0, 2.0);
// $p->x = 5.0; // Error: Cannot modify readonly property Point::$x
```

### 41. What are enums in PHP (8.1+), and what's the difference between a pure enum and a backed enum?

`enum` defines a fixed set of named cases as a proper type, replacing the older convention of class constants for a fixed set of values (which gave no type safety — any `int` could be passed where a "status" was expected). A **pure enum** has cases with no underlying scalar value. A **backed enum** (`enum Status: string`) associates each case with a scalar (`int` or `string`), enabling serialization to/from that value.

```php
enum Status: string {
    case Draft = "draft";
    case Published = "published";
    case Archived = "archived";

    public function label(): string { // enums can have methods, like classes
        return match($this) {
            Status::Draft => "Draft",
            Status::Published => "Published",
            Status::Archived => "Archived",
        };
    }
}
$status = Status::from("published"); // Status::Published
echo $status->value;  // "published"
echo $status->label(); // "Published"
```

### 42. What is the difference between an abstract method and a final method?

An `abstract` method declares a signature with no body, forcing every concrete subclass to implement it — used inside `abstract class`es. A `final` method (or `final class`) is the opposite: it explicitly forbids overriding (or, for a class, forbids being extended at all) — used to lock down behavior that must never be changed by a subclass, such as a security-critical validation step, protecting against a subtle LSP violation (`oop_solid_design_patterns.md` Q21) introduced by an unexpected override.

### 43. How does PHP handle multiple inheritance, and how do traits and interfaces work around that restriction?

PHP classes support only single inheritance (`extends` one parent), avoiding the diamond problem (`oop_solid_design_patterns.md` Q13) entirely at the class level. Interfaces work around the restriction for *contracts* (a class can `implement` many). Traits work around it for *implementation reuse* (a class can `use` many) — but if two used traits conflict, PHP forces you to resolve it explicitly (Q37) rather than silently picking one, sidestepping the ambiguity C++ multiple inheritance runs into.

### 44. What is an abstract class in PHP, and when can it not be instantiated?

An `abstract class` can never be instantiated directly with `new` — attempting to do so throws an `Error` — because it may contain unimplemented `abstract` methods with no body to execute. It exists purely to be extended, providing shared implementation plus a contract subclasses must complete (see Q35's `Employee` example).

### 45. What is the `instanceof` operator, and how does it relate to interfaces vs classes?

`$obj instanceof ClassOrInterfaceName` checks whether an object is an instance of a given class (including subclasses) or implements a given interface, returning a `bool`. It works identically whether the right-hand side is a class or an interface — `$car instanceof Vehicle` is true whether `Vehicle` is a base class `Car extends`, or an interface `Car implements`.

### 46. What's the difference between `clone` and simply assigning an object to a new variable?

Assigning an object to another variable (`$b = $a;`) copies the object **handle**, not the object — both variables reference the same underlying object, and mutating one affects the other. `clone $a` creates a genuinely separate object with the same property values (a shallow copy — nested objects are still shared references unless you implement `__clone()` to deep-copy them).

```php
class Box { public array $items = []; }
$a = new Box();
$b = $a;       // $b and $a are the SAME object
$c = clone $a; // $c is a distinct copy

$a->items[] = "x";
var_dump($b->items); // ["x"] — affected, same object
var_dump($c->items); // [] — unaffected, separate object
```

### 47. What are PHP's abstract, final, and static keywords used for at the class level (not just methods)?

`abstract class` — cannot be instantiated, must be extended (Q44). `final class` — cannot be extended at all (Q42). A class itself can't be declared `static` in PHP (unlike C# static classes) — the closest equivalent is a class with only `static` methods/properties and a `private` (or otherwise blocked) constructor, commonly used for utility/helper classes or the Singleton pattern.

### 48. What is dependency injection in PHP, and how do frameworks like Laravel/Symfony automate it?

Dependency injection means supplying a class's dependencies (typically interfaces) from outside rather than having it construct them internally — the same principle covered generally in `oop_solid_design_patterns.md` Q23–24. PHP frameworks provide a **service/DI container** that uses reflection to inspect a class's constructor type hints and automatically resolve and inject the concrete implementations bound to those interfaces, so most classes never manually call `new` on their own dependencies:

```php
interface PaymentGateway { public function charge(int $cents): void; }
class StripeGateway implements PaymentGateway {
    public function charge(int $cents): void { /* ... */ }
}
class CheckoutService {
    public function __construct(private PaymentGateway $gateway) {} // container auto-injects StripeGateway
}
```

### 49. What is method chaining (fluent interfaces) in PHP, and how do you implement it?

A pattern where each method returns `$this`, letting calls be chained together in a single expression — common in query builders (`$query->where(...)->orderBy(...)->limit(10)`) and the Builder pattern (`oop_solid_design_patterns.md` Q37).

```php
class QueryBuilder {
    private array $wheres = [];
    public function where(string $condition): static {
        $this->wheres[] = $condition;
        return $this;
    }
    public function toSql(): string {
        return "SELECT * FROM table WHERE " . implode(" AND ", $this->wheres);
    }
}
echo (new QueryBuilder())->where("age > 18")->where("active = 1")->toSql();
```

### 50. What is the difference between a static property/method and an instance property/method, and what's a common pitfall with static state?

Static members belong to the class itself — one shared copy across all usage, accessed via `ClassName::$property` or `ClassName::method()` rather than through an instance. The common pitfall: static state persists for the lifetime of the PHP process/request and is shared across everything using that class, which makes static properties a hidden form of global mutable state — the same testing/coupling problems flagged for Singleton in `oop_solid_design_patterns.md` Q34, and especially dangerous in long-running PHP processes (e.g. Swoole/RoadRunner workers) where static state now leaks *between* requests, unlike PHP's traditional per-request process model where it was implicitly reset (see Q105).

---

## Error & Exception Handling

### 51. What's the difference between an "error" and an "exception" in PHP?

Historically, PHP distinguished **errors** (engine-level failures like calling an undefined function, or running out of memory) — traditionally not catchable — from **exceptions** (`Exception`, application-level failures explicitly thrown and designed to be caught). PHP 7 unified this by introducing a `Throwable` interface implemented by both `Error` (now catchable) and `Exception`, so a single `catch (Throwable $e)` can handle both categories — but semantically, `Error` still represents a lower-level failure the code likely can't meaningfully recover from, versus `Exception` representing an expected, handleable failure condition.

### 52. How does try/catch/finally work in PHP?

```php
try {
    $result = riskyOperation();
} catch (InvalidArgumentException $e) {
    // handle a specific, expected failure
    echo "Bad input: " . $e->getMessage();
} catch (Throwable $e) {
    // catch-all for anything else, including Errors
    echo "Unexpected failure: " . $e->getMessage();
} finally {
    // always runs, whether an exception was thrown or not — used for cleanup
    echo "Cleanup done";
}
```

Multiple `catch` blocks are evaluated top-to-bottom, and the first matching type (by class or interface) handles the exception — order matters, more specific exception types should come before more general ones.

### 53. How do you create a custom exception class?

Extend the built-in `Exception` (or a more specific built-in subclass like `RuntimeException`, `InvalidArgumentException`) to create a domain-specific exception type, often adding extra context:

```php
class InsufficientFundsException extends RuntimeException {
    public function __construct(private float $shortfall) {
        parent::__construct("Insufficient funds: short by \${$shortfall}");
    }
    public function getShortfall(): float {
        return $this->shortfall;
    }
}

try {
    throw new InsufficientFundsException(25.50);
} catch (InsufficientFundsException $e) {
    echo $e->getShortfall(); // 25.50 — extra context beyond just a message string
}
```

### 54. What is exception chaining, and why is it useful?

The `Exception` constructor accepts an optional third argument, `$previous`, that links the new exception to the one that caused it — preserving the full causal chain instead of losing the original error's context when re-throwing a higher-level exception:

```php
try {
    $pdo->query("SELECT ...");
} catch (PDOException $e) {
    throw new RepositoryException("Failed to fetch user", previous: $e);
}
// $repositoryException->getPrevious() returns the original PDOException, with its own stack trace intact
```

### 55. What are PHP's built-in SPL exception classes, and why use them instead of the base `Exception`?

The Standard PHP Library (SPL) provides more specific exception subclasses — `InvalidArgumentException`, `OutOfRangeException`, `OutOfBoundsException`, `LengthException`, `DomainException`, `RangeException`, `RuntimeException`, `LogicException`, `UnexpectedValueException` — that communicate the *nature* of the failure through the type itself, letting callers `catch` selectively (e.g. catch only `InvalidArgumentException` to retry with corrected input, while letting a `LogicException` — a programmer bug — propagate uncaught). Using the generic base `Exception` for everything discards this information and forces every catch site to inspect the message string instead.

### 56. What is `set_error_handler()` / `set_exception_handler()`, and when would you use one?

`set_error_handler()` registers a custom callback for traditional PHP errors/warnings/notices (things like accessing an undefined array key) — commonly used to convert them into thrown `ErrorException`s so they participate in normal try/catch flow instead of silently logging and continuing. `set_exception_handler()` registers a last-resort handler for any exception that propagates all the way to the top of the script uncaught — used to log the failure and render a generic error page instead of letting PHP dump a raw stack trace to the response (a security concern in production, see Q102).

### 57. What's the difference between throwing an exception and returning an error code/null?

Returning an error indicator (`null`, `false`, or an error code) is easy to silently ignore — the caller can forget to check the return value and continue with invalid data, and the language won't stop them. Throwing an exception forces the call stack to either handle it explicitly or propagate it — the failure can't be silently swallowed by omission. The general trade-off: reserve exceptions for genuinely exceptional/unexpected conditions (a database connection drop, a violated invariant) rather than routine, expected outcomes (e.g. "user not found" during a lookup one legitimately expects to sometimes miss) where a nullable return is often a clearer contract.

---

## Namespaces, Autoloading & Composer

### 58. What are PHP namespaces, and what problem do they solve?

Namespaces (`namespace App\Services;`) organize classes/functions/constants into a hierarchical naming scheme, preventing name collisions between your own code and third-party libraries that might otherwise both define a class named e.g. `Collection` or `Request`. A fully qualified name looks like `App\Services\UserService`, and other files reference it via `use App\Services\UserService;` at the top of the file, then just `UserService` in the body.

```php
// src/Services/UserService.php
namespace App\Services;
class UserService { /* ... */ }

// somewhere else
namespace App\Controllers;
use App\Services\UserService;
$service = new UserService(); // resolves to App\Services\UserService
```

### 59. What is autoloading, and how does PSR-4 work?

Autoloading lets PHP locate and load a class file automatically the first time that class is referenced, instead of requiring a manual `require` for every file. **PSR-4** is the standard convention mapping namespace segments directly to directory paths — a class `App\Services\UserService` is expected to live at `src/Services/UserService.php` (given a configured base namespace `App\` → `src/`). Composer generates and registers a PSR-4 autoloader automatically based on the `autoload` section of `composer.json`, so in practice you rarely write autoloading logic by hand.

```json
{
  "autoload": {
    "psr-4": { "App\\": "src/" }
  }
}
```

### 60. What is `spl_autoload_register()`?

The lower-level mechanism autoloading is built on — it registers a callback function that PHP invokes automatically whenever an undefined class is referenced, giving that callback a chance to locate and `require` the matching file before PHP gives up and throws a fatal "class not found" error. Multiple autoloaders can be registered and are tried in order; Composer's generated autoloader is itself just a call to `spl_autoload_register()` under the hood.

### 61. What is Composer, and what problem does it solve?

Composer is PHP's dependency/package manager — it resolves and downloads third-party libraries listed in `composer.json` (along with their own transitive dependencies) into a `vendor/` directory, generates the PSR-4 autoloader for both your code and installed packages, and locks exact resolved versions in `composer.lock` so every environment (dev, CI, production) installs identical versions. It plays the same role as `npm`/`yarn` for Node or `pip`/`poetry` for Python.

### 62. What's the difference between `composer.json` and `composer.lock`, and why commit both to version control?

`composer.json` declares your dependencies with version *constraints* (e.g. `"^8.0"` — allow any 8.x release). `composer.lock` records the *exact* resolved versions actually installed, including every transitive dependency's exact version. Committing both ensures `composer install` (which reads the lock file) reproduces an identical dependency tree across every machine and every deploy — without the lock file, two developers running `composer install` days apart could silently end up with different minor/patch versions of the same declared dependency (`composer update` is the command that intentionally re-resolves and rewrites the lock file to newer versions).

### 63. What are Composer's `require` vs `require-dev` sections?

`require` lists dependencies needed to actually run the application in production (e.g. a framework, an HTTP client). `require-dev` lists dependencies only needed during development (e.g. PHPUnit, a static analyzer like PHPStan, a code-style fixer) — running `composer install --no-dev` in a production deployment skips installing these, keeping the production `vendor/` directory smaller and avoiding shipping test/dev tooling to servers.

---

## Modern PHP Features

### 64. What is the `match` expression (PHP 8.0+), and how does it differ from `switch`?

`match` is a strict-comparison, expression-based alternative to `switch`: it uses `===` (no type coercion), requires no `break` (no fallthrough — the classic `switch` bug), must be exhaustive or include a `default` arm (otherwise it throws `UnhandledMatchError`), and returns a value directly since it's an expression, not a statement.

```php
$status = 2;
$label = match($status) {
    1 => "Pending",
    2, 3 => "Active", // multiple conditions per arm
    default => "Unknown",
};
echo $label; // "Active"
```

### 65. What is the nullsafe operator (`?->`), PHP 8.0+?

Short-circuits a chained method/property access, returning `null` immediately instead of throwing an error if any link in the chain is `null` — replacing verbose nested `isset()`/ternary checks:

```php
// Before PHP 8.0
$city = null;
if ($order !== null && $order->getCustomer() !== null) {
    $city = $order->getCustomer()->getCity();
}

// PHP 8.0+
$city = $order?->getCustomer()?->getCity(); // null if $order or getCustomer() returns null
```

### 66. What are union types and intersection types (PHP 8.0/8.1+)?

**Union types** (`int|string $value`) let a parameter/return/property accept more than one specific type instead of falling back to no type hint at all. **Intersection types** (`Countable&Iterator $collection`, PHP 8.1+) require a value to satisfy *all* listed types/interfaces simultaneously — useful when a parameter needs to guarantee multiple capabilities at once (e.g. something that's both iterable and countable).

```php
function formatId(int|string $id): string {
    return is_int($id) ? "#$id" : $id;
}
```

### 67. What are attributes (PHP 8.0+), and how do they compare to docblock annotations?

Attributes (`#[Attribute]`) are structured, first-class metadata attached to classes/methods/properties, replacing the older convention of parsing free-text docblock comments (`@Route("/users")`) for the same purpose. Because attributes are real PHP syntax (parsed by the engine, inspectable via Reflection), they're statically analyzable and IDE-friendly in a way string-based docblocks never were:

```php
#[Route("/users", methods: ["GET"])]
class UserController {
    #[Deprecated("Use findById() instead")]
    public function find(int $id): User { /* ... */ }
}
```

Frameworks like Symfony use attributes heavily for routing, validation, and dependency injection configuration.

### 68. What are Fibers (PHP 8.1+)?

Fibers provide primitive, low-level cooperative multitasking within a single thread — a function can `Fiber::suspend()` in the middle of execution and be resumed later from exactly where it paused, without unwinding the call stack. They're the low-level building block async libraries (like ReactPHP, Amp, or Laravel Octane's internals) use to implement `async`/`await`-style APIs on top of — most application code doesn't use `Fiber` directly, similar to how most JS code uses `async`/`await` rather than raw generators/callbacks.

### 69. What is the `never` return type (PHP 8.1+)?

Declares that a function never returns normally — it always either throws an exception or terminates the script (`exit`/`die`), useful for helper functions like a custom error-redirect or an assertion helper, letting static analysis tools understand that code after a call to such a function is unreachable.

```php
function redirectToLogin(): never {
    header("Location: /login");
    exit;
}
```

### 70. What are readonly classes (PHP 8.2+)?

`readonly class Point { public function __construct(public float $x, public float $y) {} }` applies `readonly` to *every* declared property at once, instead of repeating the `readonly` keyword on each property individually — a shorthand for building fully immutable value objects (Q40) with less boilerplate.

### 71. What is the difference between PHP 8's `enum` and older-style class constants for representing a fixed set of values?

Class constants (`const STATUS_DRAFT = 'draft';`) give no type safety — any string could be passed where a status was expected, and there's no engine-level guarantee only valid values are used. `enum` cases (Q41) are a real, distinct type — a parameter typed `Status $status` can only ever receive an actual `Status::` case, and IDEs/static analyzers can exhaustively check `match` arms against all defined cases, catching a missed case at analysis time instead of at runtime.

### 72. What are the new array functions/features added across PHP 8.x (e.g. `array_is_list`, `array_find`)?

`array_is_list()` (8.1+) checks whether an array's keys are sequential integers starting at 0 — replacing a common manual `array_keys($arr) === range(0, count($arr) - 1)` check. `array_find()`, `array_any()`, `array_all()` (8.4+) add direct predicate-based searching/checking without manually looping or reaching for `array_filter()` plus reindexing just to test existence.

```php
var_dump(array_is_list([1, 2, 3]));            // true
var_dump(array_is_list([1 => "a", 0 => "b"])); // false — not sequential from 0

$users = [["name" => "Ana", "age" => 17], ["name" => "Leo", "age" => 22]];
$adult = array_find($users, fn($u) => $u["age"] >= 18); // ["name" => "Leo", "age" => 22]
```

### 73. What are property hooks (PHP 8.4+)?

A new syntax letting a property define `get`/`set` behavior directly on the property declaration itself, without needing separate `__get`/`__set` magic methods or manual getter/setter method pairs — computed or validated properties that still read/write with plain `$obj->prop` syntax:

```php
class Temperature {
    public float $celsius;
    public float $fahrenheit {
        get => $this->celsius * 9 / 5 + 32;
        set(float $value) => $this->celsius = ($value - 32) * 5 / 9;
    }
}
$t = new Temperature();
$t->celsius = 100;
echo $t->fahrenheit; // 212 — computed on read
```

### 74. What are named arguments, and how do they interact with default parameters?

Named arguments (Q32) let you skip earlier optional parameters by name instead of passing their defaults explicitly by position — improving both readability at the call site and resilience to parameter reordering, since named arguments bind by name rather than position:

```php
function createUser(string $name, string $role = "user", bool $active = true) { /* ... */ }

createUser(name: "Ana", active: false); // skips $role, uses its default, sets $active directly
```

### 75. How does PHP's version release cycle work, and why does it matter for interview/production context (EOL, deprecations)?

PHP follows an annual major/minor release cadence (8.0, 8.1, 8.2, ...) with each version receiving roughly 2 years of active support followed by 1 year of security-only fixes, after which it reaches End of Life (EOL) and stops receiving patches entirely — running an EOL version in production means unpatched security vulnerabilities. This matters practically: features often get deprecated one version before removal (a deprecation notice, not a hard break), so upgrading regularly avoids a painful multi-version jump later, and interviewers may probe whether you track which PHP version a given feature (e.g. enums, readonly properties) actually requires.

---

## Database Access & PDO

### 76. What is PDO, and how does it differ from the older `mysqli` extension?

PDO (PHP Data Objects) is a database-agnostic abstraction layer — the same PDO API works against MySQL, PostgreSQL, SQLite, and others by swapping the connection DSN/driver, whereas `mysqli` is MySQL-specific. PDO also provides a consistent, object-oriented interface for prepared statements across all supported databases. `mysqli` remains slightly faster for MySQL-only code and offers some MySQL-specific features PDO doesn't expose, but PDO is generally preferred for its portability and cleaner API, especially in framework code (Eloquent and Doctrine both build on PDO).

### 77. What is a prepared statement, and why does it prevent SQL injection?

A prepared statement sends the SQL query structure to the database separately from the user-supplied data — placeholders (`?` or `:name`) mark where values go, and the database driver binds the actual values afterward without ever re-parsing them as part of the SQL syntax. Because user input is never concatenated directly into the SQL string, there's no way for malicious input like `' OR '1'='1` to be interpreted as SQL syntax — it's always treated as a literal data value (see also Q96).

```php
$stmt = $pdo->prepare("SELECT * FROM users WHERE email = :email");
$stmt->execute(["email" => $userInput]); // $userInput can never alter the query structure
$user = $stmt->fetch();
```

### 78. What's the difference between `bindParam()` and `bindValue()`?

`bindValue($param, $value)` binds the value immediately, at the time of the call — later changes to the original variable don't affect what gets sent. `bindParam($param, &$variable)` binds a *reference* to the variable, so its value is read lazily at `execute()` time — useful in a loop where you want to bind once and change the variable before each `execute()` call rather than re-binding every iteration.

### 79. How do you handle database transactions with PDO?

`$pdo->beginTransaction()`, then either `$pdo->commit()` on success or `$pdo->rollBack()` on failure, wrapped in try/catch — ensures a group of related writes either all succeed together or none do, preserving data consistency (e.g. debiting one account and crediting another must both happen or neither should).

```php
try {
    $pdo->beginTransaction();
    $pdo->prepare("UPDATE accounts SET balance = balance - ? WHERE id = ?")->execute([100, 1]);
    $pdo->prepare("UPDATE accounts SET balance = balance + ? WHERE id = ?")->execute([100, 2]);
    $pdo->commit();
} catch (PDOException $e) {
    $pdo->rollBack();
    throw $e;
}
```

### 80. What PDO fetch modes are commonly used, and what do they return?

`PDO::FETCH_ASSOC` returns each row as an associative array keyed by column name. `PDO::FETCH_OBJ` returns each row as a `stdClass` object with columns as properties. `PDO::FETCH_CLASS` maps each row directly onto an instance of a specified custom class, matching column names to public properties — useful for hydrating domain objects directly from a query without manual mapping code. The fetch mode is set either per-call (`$stmt->fetch(PDO::FETCH_ASSOC)`) or globally on the connection via `PDO::ATTR_DEFAULT_FETCH_MODE`.

### 81. What is the N+1 query problem, and how does it show up in PHP ORM code (e.g. Eloquent)?

Fetching a list of parent records, then looping over them and issuing a separate query per record to fetch related data, results in 1 query for the parents plus N queries for their relations — instead of 2 queries total. In Eloquent, this happens when accessing a relationship inside a loop without eager loading:

```php
// N+1: one query for posts, then one query per post to fetch its author
$posts = Post::all();
foreach ($posts as $post) {
    echo $post->author->name; // triggers a separate query per iteration
}

// Fixed: eager load the relation up front, 2 queries total
$posts = Post::with('author')->get();
foreach ($posts as $post) {
    echo $post->author->name; // author already loaded, no extra query
}
```

### 82. What is database connection pooling, and does traditional PHP (per-request process model) need it the same way Node does?

Connection pooling reuses a set of already-open database connections across requests instead of opening/closing a new connection for every request, avoiding the overhead of the TCP/auth handshake each time. Traditional PHP (PHP-FPM, one process per request, discarding all state at the end) can't pool connections *within* a single PHP process across requests, so it instead typically relies on either persistent connections (`PDO::ATTR_PERSISTENT`, kept alive at the OS/webserver-worker level between requests) or an external pooler (e.g. PgBouncer for PostgreSQL) sitting between PHP and the database. Long-running PHP runtimes (Swoole, RoadRunner, Laravel Octane) behave more like Node and can maintain an in-process connection pool directly, the same way a persistent Node server does.

---

## Laravel & Symfony Essentials

### 83. What is Laravel, and what's its high-level architecture?

Laravel is PHP's most widely used full-stack MVC framework — it provides routing, an ORM (Eloquent), a templating engine (Blade), a service container for dependency injection, a queue system, and a large first-party ecosystem (Sanctum for auth, Horizon for queue monitoring). Requests flow through a front controller (`public/index.php`) into the HTTP kernel, through registered middleware, to a matched route/controller, which typically talks to Eloquent models and returns a response (a view, JSON, or a redirect).

### 84. What is Eloquent, and how does it implement the Active Record pattern?

Eloquent is Laravel's ORM, built on the **Active Record** pattern — each model class corresponds to a database table, and each model *instance* both represents a row **and** carries the methods to save/update/delete itself (unlike Data Mapper ORMs like Doctrine, where persistence logic lives in a separate repository/mapper object).

```php
class Post extends Model {
    protected $fillable = ["title", "body"];
}

$post = new Post(["title" => "Hello", "body" => "World"]);
$post->save(); // the model instance persists itself

$post = Post::find(1);
$post->title = "Updated";
$post->save();
```

### 85. What is Laravel's service container, and how does automatic dependency resolution work?

The service container is Laravel's dependency injection container — it resolves class dependencies automatically using reflection on constructor type hints, and lets you explicitly `bind()` an interface to a concrete implementation so type-hinted interfaces throughout the app resolve to the right class without manual wiring at every call site (the same general DI pattern from `oop_solid_design_patterns.md` Q23–24, automated by the framework):

```php
// In a service provider
$this->app->bind(PaymentGateway::class, StripeGateway::class);

// Anywhere else — Laravel auto-injects a StripeGateway instance
class CheckoutController {
    public function __construct(private PaymentGateway $gateway) {}
}
```

### 86. What is middleware in Laravel, and what's a common use case?

Middleware are classes that intercept an HTTP request before it reaches the route handler (and/or the response before it's sent back), forming a pipeline each request passes through — used for cross-cutting concerns like authentication checks, CORS headers, rate limiting, and logging, without duplicating that logic in every controller.

```php
class EnsureUserIsActive {
    public function handle(Request $request, Closure $next) {
        if (!$request->user()?->is_active) {
            abort(403, "Account disabled");
        }
        return $next($request); // pass control to the next middleware/handler
    }
}
```

### 87. What are Laravel migrations, and why use them instead of manually altering the database?

Migrations are version-controlled PHP files describing schema changes (`Schema::create(...)`, `Schema::table(...)`) that can be run (`migrate`) or reversed (`migrate:rollback`) in order, keeping every environment's database schema reproducible and in sync with the codebase's git history — the schema equivalent of not manually SSH-ing into a server to edit code.

```php
Schema::create('posts', function (Blueprint $table) {
    $table->id();
    $table->string('title');
    $table->text('body');
    $table->timestamps();
});
```

### 88. What is Symfony, and how does it compare to Laravel?

Symfony is PHP's other major full-stack framework, built around a strict adherence to design-by-contract and reusable components (many of which Laravel itself depends on under the hood, e.g. the HttpFoundation and Console components) — it tends to favor more explicit configuration (YAML/attributes/PHP config) and stricter architectural conventions, whereas Laravel favors "convenience by default" (more magic, more batteries included, e.g. Eloquent's Active Record vs Symfony's typical pairing with Doctrine's Data Mapper). Symfony is often chosen for larger enterprise codebases valuing explicitness and long-term stability; Laravel is often chosen for faster time-to-market and a larger ecosystem of first-party packages.

### 89. What are Eloquent's relationship types (hasOne, hasMany, belongsTo, belongsToMany)?

`hasOne`/`hasMany` — the current model owns the foreign key on the *other* table (e.g. a `User hasMany Post`, where `posts.user_id` references `users.id`). `belongsTo` — the inverse; the current model *holds* the foreign key referencing the other table (`Post belongsTo User` via `posts.user_id`). `belongsToMany` — a many-to-many relationship mediated by a pivot table (e.g. `User belongsToMany Role` via a `role_user` pivot table with `user_id`/`role_id`).

```php
class User extends Model {
    public function posts(): HasMany { return $this->hasMany(Post::class); }
    public function roles(): BelongsToMany { return $this->belongsToMany(Role::class); }
}
```

### 90. What is Laravel's queue system, and why offload work to a queue?

Laravel queues let time-consuming or non-critical work (sending an email, processing an uploaded video, calling a slow third-party API) be pushed onto a background job processed asynchronously by a separate worker process, instead of making the HTTP request wait for that work to finish before responding — dramatically improving perceived response time for the user, and isolating a slow/flaky dependency from taking down the request-handling path.

```php
class SendWelcomeEmail implements ShouldQueue {
    public function __construct(private User $user) {}
    public function handle(): void {
        Mail::to($this->user)->send(new WelcomeEmail($this->user));
    }
}
SendWelcomeEmail::dispatch($user); // returns to the caller immediately; a worker processes it later
```

---

## Testing with PHPUnit

### 91. What is PHPUnit, and what's the basic structure of a test?

PHPUnit is PHP's standard unit-testing framework. A test is a method (conventionally prefixed `test` or annotated `#[Test]`) inside a class extending `TestCase`, using `assert*` methods to check expected outcomes:

```php
use PHPUnit\Framework\TestCase;

class CalculatorTest extends TestCase {
    public function testAddReturnsSum(): void {
        $calculator = new Calculator();
        $this->assertEquals(5, $calculator->add(2, 3));
    }
}
```

### 92. What's the difference between a unit test, an integration test, and a feature test in a typical PHP/Laravel project?

A **unit test** exercises a single class/method in isolation, with all dependencies mocked/faked — fast, no database or filesystem access. An **integration test** exercises multiple real components together (e.g. a repository class against a real test database) to verify they cooperate correctly. A **feature test** (Laravel's term) drives the application through its actual entry point — an HTTP request to a route — asserting on the resulting response, closer to an end-to-end test of one feature slice.

### 93. What are mocks and stubs in PHPUnit, and when do you use them?

A **stub** returns predetermined/canned responses to method calls, used to isolate the class under test from a real dependency's actual behavior. A **mock** additionally asserts *how* it was used — e.g. that a method was called exactly once with specific arguments — verifying interaction/behavior, not just supplying data.

```php
public function testNotifiesUserOnOrderComplete(): void {
    $mailer = $this->createMock(Mailer::class);
    $mailer->expects($this->once())
           ->method('send')
           ->with($this->equalTo('ana@example.com'));

    $service = new OrderService($mailer);
    $service->completeOrder($order); // should internally call $mailer->send() exactly once
}
```

### 94. What are data providers in PHPUnit?

A method (annotated `#[DataProvider('methodName')]`) that returns an array of argument sets, letting a single test method run repeatedly against many input/expected-output pairs without duplicating the test body:

```php
class MathTest extends TestCase {
    #[DataProvider('additionCases')]
    public function testAdd(int $a, int $b, int $expected): void {
        $this->assertSame($expected, $a + $b);
    }

    public static function additionCases(): array {
        return [
            [1, 1, 2],
            [0, 0, 0],
            [-1, 1, 0],
        ];
    }
}
```

### 95. What is code coverage, and what does a high percentage actually guarantee (and not guarantee)?

Code coverage measures what percentage of lines/branches were executed at least once while running the test suite (`phpunit --coverage-html`). High coverage guarantees code was *executed* during tests, but not that it was *correctly asserted* — a test with no assertions still counts as full coverage for the lines it runs, so coverage percentage is a useful smell (very low coverage definitely means undertested code) but a poor proxy for actual test quality on its own.

---

## Security

### 96. What is SQL injection, and how do you prevent it in PHP?

SQL injection is an attack where untrusted input is concatenated directly into a SQL query string, letting an attacker inject their own SQL syntax (e.g. `' OR '1'='1' --`) to bypass authentication or extract data. Prevention: always use prepared statements with bound parameters (Q77) instead of string-concatenating user input into SQL — never build a query with `"SELECT * FROM users WHERE email = '$email'"`.

### 97. What is XSS (Cross-Site Scripting), and how do you prevent it when rendering PHP output?

XSS occurs when untrusted user input is rendered into an HTML page without escaping, letting an attacker inject a `<script>` tag or event handler that executes in another user's browser session (e.g. stealing their session cookie). Prevention: escape all user-supplied output with `htmlspecialchars($value, ENT_QUOTES, 'UTF-8')` before embedding it in HTML — template engines like Blade (`{{ $value }}`) and Twig (`{{ value }}`) auto-escape by default, which is why raw/unescaped output helpers (`{!! $value !!}` in Blade) should only ever be used for content you're certain is already safe HTML.

### 98. What is CSRF (Cross-Site Request Forgery), and how do PHP frameworks defend against it?

CSRF tricks a logged-in user's browser into submitting a request to your app (e.g. a form on an attacker's site auto-submitting to `your-app.com/transfer-funds`) using the victim's existing session cookie, without their consent. Defense: a unique, unpredictable CSRF token is embedded in every state-changing form and verified server-side on submission — since the attacker's page has no way to know or read that token (same-origin policy prevents reading it via JS), a forged request can't include a valid one. Laravel includes this via `@csrf` in Blade forms and automatic verification middleware; it's enabled by default in most modern PHP frameworks.

### 99. How should passwords be stored, and what does PHP's `password_hash()` do?

Passwords must never be stored in plaintext or with a fast, reversible/general-purpose hash (like plain MD5/SHA-256) — those are crackable at high speed with commodity hardware if the hash database leaks. `password_hash($password, PASSWORD_DEFAULT)` uses a slow, purpose-built algorithm (currently bcrypt by default, with Argon2 available) that includes an automatically generated random salt embedded in the output string, and `password_verify($password, $hash)` checks a plaintext attempt against the stored hash without ever needing to store or compare the plaintext directly.

```php
$hash = password_hash($password, PASSWORD_DEFAULT); // store $hash in the database
if (password_verify($submittedPassword, $hash)) {
    // login success
}
```

### 100. What is mass assignment vulnerability, and how does Laravel's `$fillable`/`$guarded` protect against it?

Mass assignment is populating a model's attributes directly from raw user input (e.g. `$user = new User($request->all());`) — if the input includes an unexpected field like `is_admin=1`, and the model has no protection, an attacker can set attributes they were never meant to control. Laravel's `$fillable` (an explicit allowlist of attributes that can be mass-assigned) or `$guarded` (a denylist, less safe by default since new columns are fillable unless added) forces the developer to explicitly declare which fields user input is allowed to set, rejecting anything else silently.

### 101. What is a session fixation attack, and how is it mitigated?

Session fixation is when an attacker sets a victim's session ID to a known value (e.g. via a crafted link containing a session ID) before the victim logs in, then uses that same known session ID to hijack the now-authenticated session. Mitigation: regenerate the session ID immediately upon a privilege change (most importantly, right after successful login) via `session_regenerate_id(true)`, invalidating whatever session ID the attacker may have pre-set.

### 102. Why is it dangerous to display detailed PHP errors/stack traces in a production environment, and how do you prevent it?

A raw error/stack trace can leak sensitive internals — file paths, database credentials embedded in a connection-string error message, third-party library versions (useful for an attacker researching known CVEs), or even fragments of source code. Prevention: set `display_errors = Off` and `error_reporting` appropriately in production `php.ini`, log errors to a file/service instead (`log_errors = On`), and use a custom exception handler (Q56) to render a generic error page to the user while the real details go only to logs/monitoring.

---

## Performance & Internals

### 103. What is OPcache, and why is it one of the highest-leverage PHP performance optimizations?

OPcache caches the compiled opcodes (Q14) of PHP scripts in shared memory, so subsequent requests skip the parse-and-compile step entirely and jump straight to execution — since PHP's default execution model recompiles from scratch on every single request, this single setting (`opcache.enable=1`) often yields a dramatic performance improvement with essentially no code changes required, and is considered close to mandatory for any production PHP deployment.

### 104. What's the difference between PHP-FPM and older CGI/mod_php execution models?

PHP-FPM (FastCGI Process Manager) maintains a pool of persistent worker processes that handle requests as they arrive, avoiding the overhead of spawning a fresh PHP process per request (the older CGI model) — it also allows tuning worker process counts independently of the web server, and supports graceful reloads without dropping in-flight requests. `mod_php` embeds the PHP interpreter directly inside Apache's worker processes; PHP-FPM decouples PHP execution from the web server entirely, communicating over FastCGI, which is why it pairs naturally with Nginx (which has no embedded PHP module of its own).

### 105. What is the difference between PHP's traditional shared-nothing, per-request process model and long-running runtimes like Swoole/RoadRunner/Laravel Octane?

Traditional PHP-FPM tears down all application state at the end of every request — no accidental state leakage between requests, but also no way to keep expensive objects (a compiled framework bootstrap, a warm DB connection pool) alive across requests without an external cache. Long-running runtimes keep the application booted in memory across many requests within the same worker process (like a Node/Java server), which can dramatically cut per-request latency by skipping framework bootstrap on every request — at the cost of a new failure mode: static properties, singletons, and any object holding request-specific state that isn't properly reset between requests will now silently leak between different users' requests (directly relevant to Q50's static-state pitfall).

### 106. What is lazy loading, and how does it apply to PHP object/ORM design?

Lazy loading defers expensive work (loading a related database record, parsing a large file) until the moment it's actually needed, rather than doing it eagerly at object construction — Eloquent relationships are lazy by default (`$post->author` triggers a query only the first time it's accessed), which is convenient but is exactly what causes the N+1 problem (Q81) when accessed inside a loop; eager loading (`with()`) is the deliberate opt-out of laziness when you already know you'll need the related data for every item.

### 107. What are common causes of memory leaks or excessive memory usage in long-running PHP scripts (queue workers, CLI scripts, Octane workers)?

Accumulating data in a static property or a global array across iterations without clearing it, registering event listeners/closures that capture large objects by reference and never get unregistered, and Eloquent's query log (which by default records every executed query for debugging) growing unbounded over a long-running worker process's lifetime unless explicitly disabled (`DB::disableQueryLog()`) in that context. In traditional per-request PHP these leaks are invisible because the process dies and frees everything after each request; they only surface once code runs inside a long-lived process (a queue worker looping for hours, or an Octane worker handling thousands of requests).

---

## Must-Know Questions Checklist

### 1. `==` vs `===`, and why PHP 8 tightened loose comparison rules

### 2. Passing by value vs by reference, and how objects are the exception

### 3. Traits vs interfaces vs abstract classes — when to use each

### 4. Late static binding — `self::` vs `static::`

### 5. Readonly properties and enums (PHP 8.1+) — what problem each solves

### 6. Constructor property promotion and named arguments

### 7. Prepared statements — why they prevent SQL injection

### 8. PSR-4 autoloading and how Composer wires it up

### 9. try/catch/finally and exception chaining

### 10. Eloquent's Active Record pattern and the N+1 query problem

### 11. CSRF and XSS — the attack and the specific PHP-level defense

### 12. `password_hash()`/`password_verify()` and why not to roll your own hashing

### 13. OPcache and why it's close to mandatory in production

### 14. Traditional PHP-FPM's per-request model vs long-running runtimes (Swoole/Octane) and the new static-state pitfall it introduces
