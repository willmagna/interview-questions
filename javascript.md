# JavaScript — Interview Q&A

> Every concept a recruiter/technical interviewer can ask about JavaScript, for a Senior Full-Stack role. Each question should be answerable out loud in under 2 minutes, with a code example if it helps. For Node.js runtime-specific concepts (event loop internals, streams, worker threads, the `fs` module, etc.), see `nodejs.md`.

---

## Index

- [Github repositories](#github-repositories)
- [Variables & Scope](#variables--scope) (Q8–11)
- [Closures](#closures) (Q12–14)
- [`this` Binding](#this-binding) (Q15–16)
- [Prototypes & Inheritance](#prototypes--inheritance) (Q17–19)
- [Equality & Type Coercion](#equality--type-coercion) (Q20–24)
- [Promises & Async/Await](#promises--asyncawait) (Q25–29)
- [Modules — CommonJS vs ESM](#modules--commonjs-vs-esm) (Q32–33)
- [Array & Object Methods](#array--object-methods) (Q34–37)
- [Array Built-in Methods — Worked Examples](#array-built-in-methods--worked-examples) (Q37a–37n, 181)
- [Destructuring, Spread/Rest, Optional Chaining](#destructuring-spreadrest-optional-chaining) (Q38–39)
- [Higher-Order Functions & Functional Concepts](#higher-order-functions--functional-concepts) (Q40–42)
- [Classes & OOP](#classes--oop) (Q43–45)
- [TypeScript](#typescript) (Q61–67)
- [Testing](#testing) (Q68–70)
- ["Explain the Output" Trick Questions](#explain-the-output-trick-questions) (Q71)
- [JavaScript Fundamentals — Additional Concepts](#javascript-fundamentals--additional-concepts) (Q77–101, 119–137, 150–151)
- [Must-Know Questions Checklist](#must-know-questions-checklist)

---

## Github repositories

### Javascript

- https://github.com/sudheerj/javascript-interview-questions#what-is-a-promise
- https://github.com/greatfrontend/top-javascript-interview-questions
- https://github.com/Devinterview-io/javascript-interview-questions

---

## Variables & Scope

### 8. What is hoisting?

JavaScript's behavior of processing declarations before execution. Functions are fully hoisted (usable before their definition in code). Variables are treated differently by declaration type: `var` is hoisted and initialized as `undefined`; `let`/`const` are hoisted but stay in the **Temporal Dead Zone (TDZ)** until their declaration line executes — accessing them before that throws a `ReferenceError`, not `undefined`.

```js
console.log(x); // undefined (hoisted, not yet assigned)
var x = 5;

console.log(y); // ReferenceError: Cannot access 'y' before initialization
let y = 5;
```

### 9. Compare `var`, `let`, and `const`.

|           | `var`                            | `let`           | `const`                           |
| --------- | -------------------------------- | --------------- | --------------------------------- |
| Scope     | function                         | block           | block                             |
| Hoisting  | hoisted, initialized `undefined` | hoisted, in TDZ | hoisted, in TDZ                   |
| Redeclare | yes                              | no              | no                                |
| Reassign  | yes                              | yes             | no (binding immutable, not value) |

### 10. Does `const` make an object immutable?

No — `const` only locks the **binding**, not the value. `const obj = {}` still allows `obj.x = 1`. For true (shallow) immutability, use `Object.freeze(obj)`.

### 11. Why does this print `3 3 3` with `var` but `0 1 2` with `let`?

```js
for (var i = 0; i < 3; i++) setTimeout(() => console.log(i), 0); // 3 3 3
for (let i = 0; i < 3; i++) setTimeout(() => console.log(i), 0); // 0 1 2
```

`var` has function scope — there's only one `i`, and by the time the callbacks run, the loop has finished and `i` is 3. `let` has block scope — it creates a **new binding per iteration**, so each callback closes over its own `i`.

---

## Closures

### 12. What is a closure?

A function that retains access to variables from its enclosing (lexical) scope even after that outer function has returned.

```js
function makeCounter() {
  let count = 0;
  return () => ++count;
}
const counter = makeCounter();
counter(); // 1
counter(); // 2
```

### 13. What are closures actually used for?

Data privacy/encapsulation, memoization, currying, function factories, and the module pattern (pre-ES modules).

### 14. Can closures cause memory leaks?

Yes — a closure keeps its referenced variables alive as long as the closure itself is reachable. Long-lived closures holding large objects (e.g. event listeners that are never removed) can leak memory.

---

## `this` Binding

### 15. How is `this` determined in JavaScript?

By **how a function is called**, not where it's defined — except for arrow functions, which capture `this` lexically from their enclosing scope at definition time.

| Call style                       | `this`                                         |
| -------------------------------- | ---------------------------------------------- |
| `obj.method()`                   | `obj`                                          |
| `func()` (plain call)            | `undefined` (strict mode) / global object      |
| `new Func()`                     | newly created instance                         |
| `func.call(ctx)` / `.apply(ctx)` | `ctx`                                          |
| `func.bind(ctx)()`               | `ctx` (permanently bound)                      |
| Arrow function                   | lexical — inherits `this` from enclosing scope |

```js
const obj = {
  name: "Will",
  regular() {
    return this.name;
  },
  arrow: () => this?.name,
};
obj.regular(); // 'Will'
obj.arrow(); // undefined — this is lexical, bound at definition (module scope)
```

### 16. Why does `this` get "lost" when passing a method as a callback, and how do you fix it?

```js
setTimeout(obj.regular, 0); // this is lost → undefined, function called plainly

setTimeout(obj.regular.bind(obj), 0); // fixed — bind permanently sets this
setTimeout(() => obj.regular(), 0); // fixed — arrow preserves call context
```

Passing `obj.regular` detaches the function from `obj`; when it's later invoked as a plain function, `this` defaults to `undefined` (strict mode) instead of `obj`.

---

## Prototypes & Inheritance

### 17. What is the prototype chain?

Every object has an internal `[[Prototype]]` link (accessible via `Object.getPrototypeOf`, historically `__proto__`). Property lookup walks up this chain until the property is found or the chain ends at `null`.

### 18. How does `class` relate to prototypes?

`class` is syntactic sugar over prototypal inheritance — methods defined in a class body end up on `ClassName.prototype`.

```js
function Animal(name) {
  this.name = name;
}
Animal.prototype.speak = function () {
  return `${this.name} makes a sound`;
};

class Dog extends Animal {
  speak() {
    return `${this.name} barks`;
  }
}
```

### 19. What's the difference between `Object.create`, `instanceof`, and `hasOwnProperty`?

- `Object.create(proto)` — creates a new object with a given prototype, without calling a constructor.
- `instanceof` — checks whether an object's prototype chain includes a given constructor's `.prototype`.
- `obj.hasOwnProperty(key)` — true only for **own** properties, unlike `key in obj` which also checks inherited ones.

---

## Equality & Type Coercion

### 20. `==` vs `===` — which should you use?

`===` (strict equality) does **not** coerce types; `==` does. Always prefer `===`, with the accepted exception of `x == null`, which conveniently checks for both `null` and `undefined` in one comparison.

### 21. What are JavaScript's falsy values?

`false, 0, -0, 0n, '', null, undefined, NaN`. Everything else is truthy — including `[]` and `{}` (empty array/object are truthy, a common gotcha).

### 22. Why is `NaN !== NaN`, and how do you check for `NaN`?

By spec, `NaN` is never equal to anything, including itself. Use `Number.isNaN(x)` (or `Object.is(x, NaN)`) instead of `x === NaN`.

### 23. What's the difference between `Object.is` and `===`?

They behave the same except for two edge cases: `Object.is(NaN, NaN)` is `true` (unlike `===`), and `Object.is(0, -0)` is `false` (unlike `===`, which treats them as equal).

### 24. Explain these coercion results.

```js
[] + []       // '' (both coerced to string, concatenated)
[] + {}       // '[object Object]'
1 + '1'       // '11' (string coercion — '+' prefers string concat if either side is a string)
1 - '1'       // 0 (numeric coercion — '-' has no string meaning, so both sides become numbers)
```

---

## Promises & Async/Await

### 25. Explain Promise states and how `async/await` relates to them.

A Promise has three states: **pending** → **fulfilled** or **rejected**, settling exactly once and staying immutable after. An `async` function always returns a Promise; `await` pauses execution until the awaited promise settles (only valid inside `async` functions, or at the top level of ESM modules).

```js
function fetchData() {
  return new Promise((resolve, reject) => {
    setTimeout(() => resolve("data"), 1000);
  });
}

async function run() {
  try {
    const data = await fetchData();
    console.log(data);
  } catch (err) {
    console.error(err);
  }
}
```

### 26. How do you handle errors with `async/await`?

Wrap `await` calls in `try/catch`, or use `.catch()` on the promise chain directly. Unhandled promise rejections print a warning and, in current Node versions, terminate the process.

### 27. Compare `Promise.all`, `allSettled`, `race`, and `any`.

| Method               | Behavior                                                                        |
| -------------------- | ------------------------------------------------------------------------------- |
| `Promise.all`        | waits for all, rejects fast on first rejection                                  |
| `Promise.allSettled` | waits for all, never rejects, returns status per promise                        |
| `Promise.race`       | resolves/rejects as soon as ANY settles                                         |
| `Promise.any`        | resolves as soon as ANY fulfills, rejects only if ALL reject (`AggregateError`) |

### 28. How do you run async operations in parallel instead of sequentially?

```js
for (const url of urls) await fetch(url); // sequential — one at a time, slow
await Promise.all(urls.map((url) => fetch(url))); // parallel — all at once, fast
```

### 29. Why doesn't `await` work inside `.forEach()`?

`forEach` doesn't wait for the async callbacks it invokes — it fires them all synchronously and returns immediately, ignoring any returned promises. Use a `for...of` loop (sequential) or `Promise.all(arr.map(...))` (parallel) instead.

---

## Modules — CommonJS vs ESM

### 32. What are the key differences between CommonJS and ES Modules?

|                     | CommonJS                     | ES Modules                                   |
| ------------------- | ---------------------------- | -------------------------------------------- |
| Syntax              | `require` / `module.exports` | `import` / `export`                          |
| Loading             | synchronous                  | asynchronous, statically analyzed            |
| Binding             | copies value at require time | live bindings (reference)                    |
| `this` at top level | `module.exports`             | `undefined`                                  |
| File extension      | `.js` (default)              | `.mjs` or `"type": "module"` in package.json |
| Tree-shaking        | no                           | yes (static structure)                       |

```js
// CommonJS
const fs = require("fs");
module.exports = { foo };

// ESM
import fs from "fs";
export const foo = () => {};
```

### 33. Is `require` synchronous or asynchronous? Is it cached?

`require` is synchronous, and Node **caches** modules — subsequent `require` calls for the same module return the same cached export object, effectively making it a singleton.

---

## Array & Object Methods

### 34. What's the difference between `map` and `forEach`?

`map` returns a **new array** built from the callback's return values; `forEach` always returns `undefined`. Don't use `forEach` when you need the transformed result.

### 35. Which array methods mutate the original array, and which return new ones?

- **Mutating:** `push`, `pop`, `splice`, `sort`, `reverse`
- **Non-mutating:** `map`, `filter`, `slice`, `concat`

### 36. Why does `[10, 2, 1].sort()` produce `[1, 10, 2]`?

`sort()` defaults to **lexicographic (string) comparison** unless you provide a comparator. For numeric sorting, always pass one: `arr.sort((a, b) => a - b)`.

### 37. What array/object methods should you know cold?

```js
arr.map(fn)          // new array, transform
arr.filter(fn)       // new array, subset
arr.reduce(fn, init) // fold to single value
arr.find(fn)         // first match or undefined
arr.some(fn) / arr.every(fn)
arr.flat(depth) / arr.flatMap(fn)
arr.includes(x)      // uses SameValueZero (handles NaN correctly, unlike indexOf)

Object.keys(obj) / Object.values(obj) / Object.entries(obj)
Object.assign(target, ...sources)  // shallow merge
{ ...obj }           // spread — shallow clone/merge
structuredClone(obj) // deep clone (native, handles circular refs)
```

---

## Array Built-in Methods — Worked Examples

### 37a. `map` — transform every element into a new array.

```js
const nums = [1, 2, 3];
const doubled = nums.map((n) => n * 2);
console.log(doubled); // [2, 4, 6]
console.log(nums); // [1, 2, 3] — original untouched
```

### 37b. `filter` — keep only elements that pass a test.

```js
const nums = [1, 2, 3, 4, 5];
const evens = nums.filter((n) => n % 2 === 0);
console.log(evens); // [2, 4]
```

### 37c. `reduce` — fold an array down to a single value.

```js
const nums = [1, 2, 3, 4];
const sum = nums.reduce((acc, n) => acc + n, 0);
console.log(sum); // 10

// Grouping — a common interview use case
const words = ["apple", "banana", "avocado", "blueberry"];
const byFirstLetter = words.reduce((acc, word) => {
  const key = word[0];
  (acc[key] ??= []).push(word);
  return acc;
}, {});
console.log(byFirstLetter); // { a: ['apple', 'avocado'], b: ['banana', 'blueberry'] }
```

### 37d. `find` / `findIndex` — locate a single element.

```js
const users = [
  { id: 1, name: "Ana" },
  { id: 2, name: "Bo" },
];
users.find((u) => u.id === 2); // { id: 2, name: 'Bo' }
users.find((u) => u.id === 99); // undefined
users.findIndex((u) => u.id === 2); // 1
users.findIndex((u) => u.id === 99); // -1
```

### 37e. `some` / `every` — test elements, return a boolean.

```js
const nums = [1, 2, 3, 4];
nums.some((n) => n > 3); // true — at least one matches
nums.every((n) => n > 0); // true — all match
nums.every((n) => n > 3); // false
```

### 37f. `includes` vs `indexOf` — checking for membership.

```js
[1, 2, NaN].includes(NaN); // true  — includes uses SameValueZero
[1, 2, NaN].indexOf(NaN); // -1    — indexOf uses strict equality, NaN !== NaN
["a", "b"].includes("b"); // true
```

### 37g. `flat` / `flatMap` — flatten nested arrays.

```js
const nested = [1, [2, 3], [4, [5, 6]]];
nested.flat(); // [1, 2, 3, 4, [5, 6]]   — default depth 1
nested.flat(Infinity); // [1, 2, 3, 4, 5, 6]      — fully flattened

const sentences = ["hello world", "foo bar"];
sentences.flatMap((s) => s.split(" ")); // ['hello', 'world', 'foo', 'bar']
// equivalent to .map(fn).flat(1), but done in one pass
```

### 37h. `sort` / `reverse` — mutate the array in place.

```js
const nums = [10, 2, 1];
nums.sort(); // [1, 10, 2]  — default is lexicographic (string) sort
nums.sort((a, b) => a - b); // [1, 2, 10]  — correct numeric ascending sort
nums.sort((a, b) => b - a); // [10, 2, 1]  — numeric descending

const arr = [1, 2, 3];
arr.reverse();
console.log(arr); // [3, 2, 1] — reverses in place
```

### 37i. `push` / `pop` / `shift` / `unshift` — add/remove from the ends.

```js
const arr = [2, 3];
arr.push(4); // arr is now [2, 3, 4], returns new length: 3
arr.pop(); // arr is now [2, 3], returns the removed item: 4
arr.unshift(1); // arr is now [1, 2, 3], returns new length: 3
arr.shift(); // arr is now [2, 3], returns the removed item: 1
```

### 37j. `slice` / `splice` — extract vs mutate a portion of an array.

```js
const arr = [1, 2, 3, 4, 5];

arr.slice(1, 3); // [2, 3] — new array, non-destructive, arr unchanged
console.log(arr); // [1, 2, 3, 4, 5]

arr.splice(1, 2); // removes 2 items starting at index 1, returns [2, 3]
console.log(arr); // [1, 4, 5] — original array mutated

arr.splice(1, 0, "a", "b"); // insert without removing (deleteCount = 0)
console.log(arr); // [1, 'a', 'b', 4, 5]
```

### 37k. `concat` / spread — combine arrays without mutating.

```js
const a = [1, 2];
const b = [3, 4];
a.concat(b); // [1, 2, 3, 4] — a and b unchanged
[...a, ...b]; // [1, 2, 3, 4] — same result, spread syntax
```

### 37l. `join` — array to string.

```js
["a", "b", "c"].join(); // 'a,b,c'  — default separator is comma
["a", "b", "c"].join(" - "); // 'a - b - c'
```

### 37m. `Array.from` / `Array.of` / `Array.isArray` — creating and checking arrays.

```js
Array.from({ length: 3 }, (_, i) => i * 2); // [0, 2, 4]
Array.from("abc"); // ['a', 'b', 'c']
Array.from(document.querySelectorAll("div")); // NodeList → real array (browser)

Array.of(7); // [7]        — unlike Array(7), which creates 7 empty slots
Array(7).length; // 7 (empty)
Array.of(7).length; // 1

Array.isArray([1, 2]); // true
Array.isArray("12"); // false
```

### 37n. `fill` / `keys` / `values` / `entries` — filling and iterating.

```js
new Array(3).fill(0); // [0, 0, 0]
[1, 2, 3].fill(9, 1); // [1, 9, 9] — fill from index 1 to end

for (const [index, value] of ["a", "b"].entries()) {
  console.log(index, value); // 0 'a', then 1 'b'
}
```

### 181. Which method finds the _position_ of an element that matches a rule, rather than the element itself?

`findIndex()` — it returns the **index** of the first element for which the callback returns `true`, or `-1` if no element matches.

```js
const nums = [4, 9, 15, 20];
nums.findIndex((n) => n > 10); // 2 — index of the first element matching the rule
nums.findIndex((n) => n > 100); // -1 — no match
```

Contrast with `find()` (see [Q37d](#37d-find--findindex--locate-a-single-element)), which returns the matching **element itself** instead of its index. Both stop iterating as soon as the first match is found, unlike `filter()`, which scans the whole array and returns every match.

---

## Destructuring, Spread/Rest, Optional Chaining

### 38. Show common destructuring and spread/rest patterns.

```js
const { a, b: renamed, ...rest } = obj;
const [first, , third] = arr;
function f(...args) {} // rest params
f(...arr); // spread into call
```

### 39. What do `?.` and `??` do, and why does `??` matter over `||`?

```js
user?.address?.street; // optional chaining — short-circuits to undefined
user?.getName?.(); // optional call
value ?? "default"; // nullish coalescing — only null/undefined, unlike ||
```

`||` falls back on **any** falsy value: `0 || 'default'` → `'default'` (bug if `0` is a valid value). `??` only falls back on `null`/`undefined`: `0 ?? 'default'` → `0` (correct).

---

## Higher-Order Functions & Functional Concepts

### 40. What is a pure function?

Same input always produces the same output, with no side effects (no mutating external state, no I/O).

### 41. What is currying, and what is function composition?

```js
const add = (a) => (b) => a + b;
add(2)(3); // 5
```

**Currying** transforms a function taking multiple arguments into a sequence of functions each taking one. **Composition** combines functions: `compose(f, g)(x) === f(g(x))`.

### 42. What's the difference between debounce and throttle?

```js
function debounce(fn, delay) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delay);
  };
}
```

**Debounce** waits for a pause in events before firing (e.g. search-as-you-type — only fire after the user stops typing). **Throttle** guarantees execution at most once per interval, regardless of how many events fire (e.g. a scroll handler).

---

## Classes & OOP

### 43. Show the main class features you should know.

```js
class Animal {
  #privateField = 0; // private field (# syntax)
  static count = 0; // static property

  constructor(name) {
    this.name = name;
    Animal.count++;
  }

  speak() {
    return `${this.name} makes a sound`;
  }

  get displayName() {
    return this.name.toUpperCase();
  } // getter
  set displayName(v) {
    this.name = v;
  } // setter

  static create(name) {
    return new Animal(name);
  } // factory
}

class Dog extends Animal {
  speak() {
    return `${super.speak()}, specifically barks`; // super call
  }
}
```

### 44. How do private fields (`#field`) differ from the `_underscore` convention?

`#field` is **true encapsulation** enforced by the engine — it's not accessible from outside the class at all (accessing it throws a `SyntaxError`/is simply not visible). `_field` is just a naming convention; it's still fully public and accessible.

### 45. Does JavaScript support multiple inheritance?

No. If you need to share behavior across unrelated classes, use **mixins** — functions that take a base class and return an extended subclass.

---

## TypeScript

### 61. What is structural typing?

TypeScript compares types by their **shape** (duck typing), not by name/declaration — if two types have compatible members, they're compatible, even if unrelated by inheritance.

### 62. `interface` vs `type` — when do they differ?

`interface` supports declaration merging (re-opening the same interface adds to it) and is generally preferred for object shapes meant to be extended. `type` supports unions, intersections, and mapped types that `interface` cannot express. For plain object shapes, they're mostly interchangeable.

### 63. What are generics, and give an example.

Generics let a function/type work over a range of types while preserving type information:

```ts
function identity<T>(x: T): T {
  return x;
}
```

### 64. Name some common utility types.

`Partial<T>`, `Pick<T, K>`, `Omit<T, K>`, `Record<K, V>`, `Readonly<T>`.

### 65. `unknown` vs `any` — why prefer `unknown`?

`any` disables type checking entirely for that value — unsafe. `unknown` also accepts any value, but **forces you to narrow the type** (via `typeof`, `instanceof`, etc.) before you can use it, keeping type safety intact.

### 66. How does type narrowing work?

Using `typeof` checks, `instanceof` checks, or discriminated unions — e.g. a shared `kind` field (`kind: 'circle' | 'square'`) that TypeScript uses to narrow the type inside conditional branches.

### 67. `enum` vs a union of string literals — which is preferred?

Union string literals (`type Shape = 'circle' | 'square'`) are often preferred because they compile to nothing at runtime (better tree-shaking) whereas `enum` generates actual runtime code.

---

## Testing

### 68. What are the levels of testing, and how do they differ?

**Unit** tests an isolated function/module. **Integration** tests multiple units together (e.g. a service plus a real DB). **E2E** tests a full user flow end-to-end through the real system.

### 69. What's the difference between mocking, stubbing, and spying?

All replace or observe a dependency to isolate the unit under test. In Jest terms: `jest.fn()` creates a mock function you can assert calls on; `jest.mock()` replaces an entire module. Know the classic distinction if asked: **Dummy** (placeholder, never used), **Stub** (returns canned data), **Spy** (wraps a real implementation, records calls), **Mock** (pre-programmed with expectations), **Fake** (working but simplified implementation).

### 70. What tools are commonly used for JS/Node testing?

Jest, Vitest, Mocha/Chai, and Supertest for HTTP assertions.

---

## "Explain the Output" Trick Questions

### 71. Walk through why each of these prints what it does.

```js
// 1. Closures in a var loop
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i));
} // 3 3 3
// var is function-scoped — one shared i, already 3 by the time callbacks run

// 2. Hoisting
console.log(x);
var x = 5; // undefined (hoisted and initialized, not ReferenceError)

// 3. Type coercion
console.log(1 + "1" - 1); // 10 ('1' + '1' via + → '11', then '11' - 1 → 10 numerically)

// 4. `this` in a nested function
const obj = {
  name: "a",
  method() {
    function inner() {
      return this;
    }
    return inner();
  },
};
obj.method(); // global object / undefined (strict) — inner() is called as a plain function

// 5. Array holes
console.log([1, , 3].length); // 3 — the hole still counts as a slot

// 6. Async ordering
console.log("start");
setTimeout(() => console.log("timeout"), 0);
Promise.resolve().then(() => console.log("promise"));
console.log("end");
// start, end, promise, timeout — sync code first, then microtasks, then macrotasks
```

---

## JavaScript Fundamentals — Additional Concepts

### 77. What is JavaScript?

JavaScript is a high-level, dynamically typed programming language mainly used to add behavior and interactivity to applications. It runs in browsers and also on the server side with runtimes like Node.js.

It supports multiple programming styles, including procedural, object-oriented, and functional programming. Today, it is one of the main languages used for web development.

### 78. What is scope in JavaScript?

Scope defines where a variable can be accessed in the code. JavaScript has global scope, function scope, and block scope.

Understanding scope is important because it controls variable visibility and helps avoid bugs caused by accidental access or reassignment.

### 79. What is lexical scope?

Lexical scope means that a function can access variables based on where it was defined in the code, not where it is called. This is determined by the structure of the source code.

Because of lexical scope, inner functions can access variables from their outer functions. This is the foundation of closures in JavaScript.

### 80. What is the temporal dead zone?

The temporal dead zone is the period between entering a scope and the moment a `let` or `const` variable is declared. During this time, the variable exists but cannot be accessed.

If you try to use it before its declaration, JavaScript throws a `ReferenceError`. This helps prevent mistakes caused by using variables too early.

### 81. What is the difference between `null` and `undefined`?

`undefined` usually means a variable has been declared but has not been assigned a value yet. It can also appear when a function does not return anything explicitly.

`null` is an intentional assignment that represents the absence of a value. In practice, `undefined` often means "not assigned," while `null` means "intentionally empty."

### 82. What is a function declaration?

A function declaration defines a named function using the `function` keyword. It is fully hoisted, so it can be called before its position in the code.

This makes function declarations useful when you want flexibility in code organization. They are commonly used for reusable named logic.

### 83. What is a function expression?

A function expression defines a function and stores it in a variable. Unlike function declarations, function expressions are not fully hoisted with their function value.

This means you cannot call them before the assignment happens. They are useful when functions are treated as values, such as callbacks or assigned behaviors.

### 84. What is an arrow function?

An arrow function is a shorter syntax for writing functions in JavaScript. It is often used for concise callbacks and functional-style code.

The main difference is that arrow functions do not have their own `this`, `arguments`, or prototype. Instead, they inherit `this` from the surrounding lexical scope.

### 85. What is a callback function?

A callback is a function passed to another function so it can be executed later. Callbacks are commonly used in event handling, asynchronous operations, and array methods.

They are a fundamental part of JavaScript, but deeply nested callbacks can make code hard to read. Promises and `async/await` were introduced to improve this.

### 86. What is the call stack?

The call stack is the structure JavaScript uses to keep track of function calls during execution. When a function is called, it is added to the stack, and when it finishes, it is removed.

Since JavaScript executes one thing at a time on the main thread, the call stack is central to how synchronous code runs. If the stack gets blocked by heavy work, other tasks must wait.

### 87. What is the difference between shallow copy and deep copy?

A shallow copy creates a new top-level object or array, but nested objects inside it still point to the same references. A deep copy duplicates everything recursively, including nested structures.

This matters because with a shallow copy, changing a nested object in one place may affect the original. Spread syntax and `Object.assign()` create shallow copies, not deep copies.

### 88. What is the difference between primitive and reference types?

Primitive types include string, number, boolean, null, undefined, bigint, and symbol. They are stored and copied by value.

Reference types such as objects, arrays, and functions are stored by reference. This means assigning them to another variable does not copy the actual content, only the reference to it.

### 89. What is immutability?

Immutability means not changing an existing value directly, but instead creating a new value with the desired change. This makes code easier to reason about and reduces side effects.

In JavaScript, primitive values are immutable by nature, but objects and arrays are mutable. Many modern coding styles encourage immutable updates for predictability.

### 90. What is the difference between `map`, `filter`, and `reduce`?

`map` transforms each element of an array and returns a new array of the same length. `filter` returns a new array containing only the elements that match a condition.

`reduce` combines all elements into a single result, such as a number, object, or array. These methods are common in JavaScript interviews because they show understanding of array processing.

### 91. What is the difference between pass by value and pass by reference in JavaScript?

JavaScript passes primitive values by value, which means a copy of the value is used. Changing one variable does not affect the other.

For objects and arrays, the value being passed is the reference itself. This is why modifying an object through one variable can affect the same object accessed through another variable.

### 92. What is `try/catch`?

`try/catch` is a mechanism for handling errors without stopping the entire program immediately. Code inside the `try` block is executed, and if an error occurs, control moves to the `catch` block.

This is useful for dealing with unexpected issues such as parsing invalid data or handling failed operations. It is also common in `async/await` flows to catch rejected Promises.

### 93. What is the purpose of `finally`?

The `finally` block runs after `try` and `catch`, regardless of whether an error happened or not. It is useful for cleanup actions that must always happen.

Examples include closing resources, resetting state, or stopping loaders. It helps ensure that certain steps are always executed.

### 94. What is a higher-order function?

A higher-order function is a function that takes another function as an argument, returns a function, or both. This is possible because functions are first-class citizens in JavaScript.

Common examples include `map`, `filter`, and `reduce`. Higher-order functions are widely used in functional programming patterns.

### 95. What does it mean that functions are first-class citizens?

In JavaScript, functions can be assigned to variables, passed as arguments, returned from other functions, and stored in data structures. This makes them first-class citizens.

This is one reason JavaScript is flexible and expressive. It allows patterns like callbacks, higher-order functions, and closures.

### 96. What is recursion?

Recursion is when a function calls itself to solve a problem by breaking it into smaller parts. It usually requires a base case to stop the repeated calls.

It can make some problems easier to express, such as tree traversal or divide-and-conquer algorithms. However, if used carelessly, it can cause stack overflow errors.

### 97. What are side effects in JavaScript?

A side effect is any operation that affects something outside the function's local scope. Examples include modifying global variables, changing object properties, writing to a file, or making a network request.

Side effects are not inherently bad, but they should be controlled carefully. Too many uncontrolled side effects make code harder to test and maintain.

### 98. What is type coercion?

Type coercion is when JavaScript automatically converts one type to another during an operation. This can happen in comparisons, string concatenation, and arithmetic.

While coercion can be convenient, it can also produce confusing behavior. Because of that, many developers prefer explicit conversions and strict equality checks.

### 99. What is the difference between `slice` and `splice`?

`slice` returns a shallow copy of a portion of an array without changing the original array. It is useful when you want a non-destructive operation.

`splice` changes the original array by adding, removing, or replacing elements. It is a mutating method and is often used when in-place modification is intended.

### 100. What is the difference between `Object.freeze()` and `const`?

`const` prevents reassignment of the variable itself, but it does not make the object or array immutable. You can still change the contents of an object stored in a `const` variable.

`Object.freeze()` prevents adding, removing, or changing properties on the object itself. However, it is shallow, so nested objects can still be modified unless they are also frozen.

### 101. What is the difference between synchronous and asynchronous code?

Synchronous code runs one line at a time and blocks the next instruction until the current one finishes. This makes execution straightforward but can freeze progress during slow operations.

Asynchronous code allows long-running tasks like timers, API calls, and file operations to be handled later, so the program can continue doing other work in the meantime.

### 119. What is the difference between `var`, `let`, and `const`?

`var` is function-scoped and can be redeclared, which can lead to unexpected behavior. `let` and `const` are block-scoped, which makes variable behavior more predictable.

`let` allows reassignment, while `const` does not allow reassignment after initialization. In modern JavaScript, `let` and `const` are preferred over `var`.

### 120. What is hoisting?

Hoisting is JavaScript's behavior of processing declarations before execution. Function declarations are hoisted fully, while variable declarations are hoisted differently depending on whether they use `var`, `let`, or `const`.

`var` is hoisted and initialized with `undefined`, while `let` and `const` are hoisted but remain unavailable until their declaration line is reached. This period is called the temporal dead zone.

### 121. What is a closure?

A closure happens when a function remembers variables from its outer scope even after that outer function has finished executing. This allows the function to keep access to data that would otherwise be gone.

Closures are useful for encapsulation, data privacy, factories, callbacks, and maintaining state between function calls.

### 122. What is the difference between `==` and `===`?

`==` compares values after performing type coercion, which means JavaScript may convert the operands before comparing them. This can sometimes produce surprising results.

`===` compares both value and type without type conversion. Because it is more predictable, `===` is generally preferred in modern JavaScript code.

### 123. What are truthy and falsy values?

Truthy values are values that behave like `true` in a boolean context, while falsy values behave like `false`. The main falsy values are `false`, `0`, `""`, `null`, `undefined`, `NaN`, and `0n`.

All other values are generally truthy, including empty arrays and empty objects. This is important in conditionals because values are often evaluated implicitly.

### 124. What is `this` in JavaScript?

`this` refers to the execution context of a function. Its value depends on how the function is called, not where the function was written.

In regular functions, `this` can change based on the caller. In arrow functions, `this` is inherited from the surrounding scope, which makes their behavior more predictable in callbacks.

### 125. What is a Promise?

A Promise is an object that represents the eventual result of an asynchronous operation. It can be in one of three states: pending, fulfilled, or rejected.

Promises make async code easier to structure than plain callbacks. They also allow chaining and centralized error handling with `.then()`, `.catch()`, and `.finally()`.

### 126. What is `async/await`?

`async/await` is syntax built on top of Promises that makes asynchronous code look more like synchronous code. An `async` function always returns a Promise, and `await` pauses execution inside that function until the Promise settles.

This improves readability, especially in flows with multiple async operations. It does not create parallelism by itself; it is just a cleaner way to work with Promises.

### 127. What is the event loop?

The event loop is the mechanism that allows JavaScript to handle asynchronous operations even though JavaScript executes code on a single main thread. It checks whether the call stack is empty and then schedules pending tasks to run.

This is why things like timers, promises, and events can happen without freezing the entire application. Understanding the event loop is essential for explaining JavaScript runtime behavior.

### 128. What are microtasks and macrotasks?

Microtasks are high-priority tasks such as Promise callbacks and `queueMicrotask`. Macrotasks include timers like `setTimeout`, `setInterval`, and some event callbacks.

After synchronous code finishes, JavaScript processes microtasks before moving to the next macrotask. This is why Promise callbacks usually run before timer callbacks.

### 129. What is destructuring?

Destructuring is a syntax that allows you to extract values from arrays or properties from objects into variables. It makes code shorter and easier to read.

It is especially useful when working with function parameters, API responses, and nested objects. It helps reduce repetitive property access.

### 130. What are spread and rest operators?

Both use the `...` syntax, but they do opposite things depending on context. Spread expands values from an array or object, while rest collects multiple values into a single variable.

Spread is commonly used for copying or merging arrays and objects. Rest is often used in function parameters or destructuring to gather remaining values.

### 131. What are prototypes in JavaScript?

Prototypes are JavaScript's mechanism for inheritance. Every object can inherit properties and methods from another object through the prototype chain.

When JavaScript cannot find a property directly on an object, it looks for it in the object's prototype, and then continues up the chain if needed. This is how shared behavior is implemented under the hood.

### 132. What are classes in JavaScript?

Classes are a cleaner syntax for creating objects and implementing inheritance. They make the code easier to read, especially for developers used to class-based languages.

Under the hood, JavaScript classes still use prototypes. So classes are mostly syntactic sugar over JavaScript's prototypal inheritance model.

### 133. What is prototypal inheritance?

Prototypal inheritance is the way JavaScript objects inherit behavior from other objects. Instead of copying methods into every object, JavaScript links objects through a prototype chain.

This makes inheritance more flexible than classical class-based inheritance. It is one of the core concepts behind how objects work in JavaScript.

### 134. What is the difference between `forEach` and `map`?

`forEach` executes a function for each array element but does not return a new array. It is mainly used for side effects, like logging or updating external state.

`map` returns a new array with transformed values. So if the goal is to create a new array from an existing one, `map` is the correct choice.

### 135. What is a pure function?

A pure function always returns the same output for the same input and does not cause side effects. It does not modify external state, perform I/O, or depend on changing outside values.

Pure functions are easier to test, debug, and reason about. They are a core idea in functional programming and often improve code quality.

### 136. What is `NaN`?

`NaN` stands for "Not a Number" and represents an invalid numeric result. For example, trying to convert a non-numeric string into a number may result in `NaN`.

A special detail is that `NaN` is not equal to itself, so `NaN === NaN` is `false`. To check for it properly, you should use `Number.isNaN()`.

### 137. What is a memory leak in JavaScript?

A memory leak happens when memory that is no longer needed is still being referenced, so the garbage collector cannot free it. Over time, this can cause increased memory usage and performance problems.

Common causes include forgotten timers, unnecessary global variables, event listeners that are never removed, and closures holding references longer than needed.

### 150. What is a module?

A module is a self-contained unit of code — usually one file — that encapsulates related functionality and exposes only the parts it chooses to via `exports`. Everything else stays private to that file's own scope, which avoids polluting the global namespace and lets you reason about a piece of code in isolation.

JavaScript has two module systems in practice: **CommonJS** (`require` / `module.exports`, Node's original system) and **ES Modules** (`import` / `export`, the language standard). See [Q32](#32-what-are-the-key-differences-between-commonjs-and-es-modules) for how they differ.

### 151. The `map()` method updates the array by performing a function on each array element. Is this TRUE or FALSE?

**FALSE.** `map()` does **not** mutate the original array — it returns a **new array** containing the results of calling the function on each element. The original array is left untouched.

```js
const nums = [1, 2, 3];
const doubled = nums.map((n) => n * 2);
console.log(doubled); // [2, 4, 6] — new array
console.log(nums); // [1, 2, 3] — original unchanged
```

If you want to actually update elements in place, you'd need a mutating approach (e.g. a `for` loop or `forEach` reassigning `arr[i]`) — `map()` is not that.

---

## Must-Know Questions Checklist

### 1. Difference between `var`/`let`/`const` and TDZ

### 2. What is a closure? Give a real use case

### 3. Explain `this` in 4 different call contexts

### 4. `==` vs `===`, list falsy values

### 5. Promise states, `Promise.all` vs `allSettled` vs `race` vs `any`

### 6. CommonJS vs ESM differences

### 7. What's the prototype chain? How does `class` relate to it?

### 8. Debounce vs throttle — implement both from memory

### 9. `unknown` vs `any` in TypeScript
