# Python — Interview Q&A

> Every concept a recruiter/technical interviewer can ask about Python, for a Senior Full-Stack/Backend role. Each question should be answerable out loud in under 2 minutes, with a code example if it helps.

---

## Index

- [Github repositories](#github-repositories)
- [Core Language & Typing](#core-language--typing) (Q1–7)
- [Data Structures](#data-structures) (Q8–15)
- [Functions](#functions) (Q16–22)
- [OOP in Python](#oop-in-python) (Q23–31)
- [Iterators, Generators & Comprehensions](#iterators-generators--comprehensions) (Q32–38)
- [Decorators](#decorators) (Q39–42)
- [Context Managers](#context-managers) (Q43–45)
- [Error Handling](#error-handling) (Q46–50)
- [The GIL & Concurrency](#the-gil--concurrency) (Q51–57)
- [Async/Await (asyncio)](#asyncawait-asyncio) (Q58–63)
- [Memory Management](#memory-management) (Q64–68)
- [Modules & Packaging](#modules--packaging) (Q69–74)
- [Standard Library Essentials](#standard-library-essentials) (Q75–79)
- [Testing](#testing) (Q80–83)
- [Web Frameworks (Flask / Django / FastAPI)](#web-frameworks-flask--django--fastapi) (Q84–90)
- [Databases & ORMs](#databases--orms) (Q91–94)
- ["Explain the Output" Trick Questions](#explain-the-output-trick-questions) (Q95–100)
- [Performance & Tooling](#performance--tooling) (Q101–105)
- [Must-Know Questions Checklist](#must-know-questions-checklist)

---

## Github repositories

### Python

- https://github.com/Devinterview-io/python-interview-questions
- https://github.com/learning-zone/python-interview-questions
- https://github.com/devAmoghS/Python-Interview-Problems-for-Practice

---

## Core Language & Typing

### 1. Is Python statically or dynamically typed?

Python is **dynamically typed** — variable types are checked at runtime, not compile time, and a variable can be rebound to a value of a different type. It is also **strongly typed** — unlike JavaScript, Python won't silently coerce a string and an int in an operation like `'1' + 1` (raises `TypeError`); you must convert explicitly.

```python
x = 5
x = 'hello'  # totally fine — x is rebound, not "changed type"

'1' + 1  # TypeError: can only concatenate str (not "int") to str
```

### 2. What's the difference between a Python `list`, `tuple`, and `set` at a glance?

`list` is ordered and mutable. `tuple` is ordered and immutable. `set` is unordered, mutable, and only stores unique, hashable elements. Choice usually comes down to: do you need order, do you need to mutate it, and do you need to prevent duplicates.

### 3. What are Python's mutable vs immutable built-in types?

**Immutable:** `int`, `float`, `bool`, `str`, `tuple`, `frozenset`, `bytes`.
**Mutable:** `list`, `dict`, `set`, `bytearray`, and most user-defined classes by default.

This matters for default function arguments (see Q17), dictionary keys (must be hashable → must be immutable), and whether passing a value to a function can let the function mutate the caller's data.

### 4. What is duck typing?

"If it walks like a duck and quacks like a duck, it's a duck" — Python cares about whether an object supports the operations/methods you use on it, not its declared type. A function that calls `.read()` on its argument works with any object that has a `.read()` method, regardless of class hierarchy.

### 5. What are type hints, and are they enforced at runtime?

Type hints (`def greet(name: str) -> str:`) document expected types for tooling (mypy, IDEs) and readability. **They are not enforced at runtime** by the interpreter itself — Python happily runs `greet(42)` even though `42` isn't a `str`. Enforcement requires a separate static type checker (`mypy`, `pyright`) or runtime validation library (`pydantic`).

```python
def add(a: int, b: int) -> int:
    return a + b

add("1", "2")  # runs fine at runtime, returns "12" — mypy would flag this as an error
```

### 6. What's the difference between `is` and `==`?

`==` compares **value equality** (calls `__eq__`); `is` compares **identity** — whether both names point to the exact same object in memory. Use `is` for `None`/`True`/`False` checks (`x is None`), `==` for everything else.

```python
a = [1, 2, 3]
b = [1, 2, 3]
a == b  # True — same values
a is b  # False — different list objects in memory

c = a
c is a  # True — same object
```

### 7. What is the difference between `*args` and `**kwargs`?

`*args` collects extra **positional** arguments into a tuple; `**kwargs` collects extra **keyword** arguments into a dict.

```python
def f(*args, **kwargs):
    print(args)    # (1, 2, 3)
    print(kwargs)  # {'x': 10, 'y': 20}

f(1, 2, 3, x=10, y=20)
```

---

## Data Structures

### 8. How does a Python `dict` work internally, and what's its time complexity?

CPython dicts are implemented as **hash tables** — keys are hashed to determine a slot, giving average **O(1)** lookup, insertion, and deletion. Since Python 3.7, dicts also preserve **insertion order** as a language guarantee (it was a CPython implementation detail in 3.6).

### 9. What makes an object hashable, and why does it matter for dict keys/set members?

An object is hashable if it implements `__hash__` (and typically `__eq__` consistently) and its hash never changes during its lifetime — which is why only immutable types are hashable by default. Dict keys and set elements must be hashable, since both are backed by hash tables that need a stable hash to locate the bucket.

```python
d = {[1, 2]: 'x'}  # TypeError: unhashable type: 'list'
d = {(1, 2): 'x'}  # fine — tuples are hashable (if their contents are)
```

### 10. List vs tuple — when would you choose one over the other?

Use a `list` for a collection that changes size or contents over its lifetime. Use a `tuple` for a fixed, immutable record (e.g. a coordinate pair, a row of fixed fields) — it also signals intent ("this won't change") and can be used as a dict key/set member since it's hashable.

### 11. What's the difference between shallow copy and deep copy in Python?

`copy.copy()` creates a new top-level container, but nested mutable objects inside it are still shared references with the original. `copy.deepcopy()` recursively copies everything, so nested objects are fully independent.

```python
import copy
original = {'items': [1, 2, 3]}
shallow = copy.copy(original)
shallow['items'].append(4)
print(original['items'])  # [1, 2, 3, 4] — nested list was shared!

deep = copy.deepcopy(original)
deep['items'].append(5)
print(original['items'])  # [1, 2, 3, 4] — untouched, deep copy is fully independent
```

### 12. What's the difference between `list.append()`, `list.extend()`, and `+`?

```python
a = [1, 2]
a.append([3, 4])   # [1, 2, [3, 4]] — adds the argument as a SINGLE element
a = [1, 2]
a.extend([3, 4])   # [1, 2, 3, 4]  — adds each element of the argument
a = [1, 2] + [3, 4]  # [1, 2, 3, 4] — new list, non-mutating
```

### 13. How do you merge two dictionaries in Python?

```python
a = {'x': 1}
b = {'y': 2}
merged = {**a, **b}          # {'x': 1, 'y': 2} — spread/merge, a and b unchanged
merged = a | b                # Python 3.9+ — same result, merge operator
a.update(b)                   # mutates a in place: {'x': 1, 'y': 2}
```

### 14. What is a `defaultdict`, and what problem does it solve?

`collections.defaultdict(factory)` auto-initializes a missing key's value using `factory()` instead of raising `KeyError` — useful for grouping/counting without manually checking `if key not in dict`.

```python
from collections import defaultdict
groups = defaultdict(list)
for word in ['apple', 'banana', 'avocado']:
    groups[word[0]].append(word)
print(dict(groups))  # {'a': ['apple', 'avocado'], 'b': ['banana']}
```

### 15. What is a `namedtuple`, and why use it over a plain tuple or a dict?

`collections.namedtuple` creates a lightweight, immutable class with named fields — you get tuple performance/immutability plus attribute access (`point.x` instead of `point[0]`), which is more readable and self-documenting than an unlabeled tuple.

```python
from collections import namedtuple
Point = namedtuple('Point', ['x', 'y'])
p = Point(1, 2)
print(p.x, p.y)  # 1 2
```

---

## Functions

### 16. What does it mean that functions are first-class objects in Python?

Functions can be assigned to variables, passed as arguments, returned from other functions, and stored in data structures — just like any other value. This is the foundation for decorators, callbacks, and higher-order functions like `map`/`filter`.

### 17. Why is using a mutable default argument (like `[]` or `{}`) a classic Python bug?

Default argument values are evaluated **once**, when the function is defined — not on every call. If the default is mutable and the function mutates it, that mutation persists across calls.

```python
def add_item(item, bucket=[]):   # BAD — bucket is created once, shared across all calls
    bucket.append(item)
    return bucket

add_item(1)  # [1]
add_item(2)  # [1, 2] — unexpected! same list object reused

def add_item_fixed(item, bucket=None):
    if bucket is None:
        bucket = []
    bucket.append(item)
    return bucket
```

### 18. What's the difference between a lambda and a regular function?

`lambda` creates a small anonymous function limited to a **single expression** (no statements, no multiple lines) that implicitly returns that expression's value. Regular `def` functions can contain any number of statements, docstrings, and multiple `return` paths.

```python
square = lambda x: x ** 2
def square(x):
    return x ** 2
```

### 19. What is a closure in Python?

A nested function that captures and remembers variables from its enclosing function's scope, even after the outer function has returned.

```python
def make_counter():
    count = 0
    def increment():
        nonlocal count  # needed to REASSIGN an enclosing variable, not just read it
        count += 1
        return count
    return increment

counter = make_counter()
counter()  # 1
counter()  # 2
```

### 20. What does the `nonlocal` keyword do, and how does it differ from `global`?

`nonlocal` lets an inner function **reassign** a variable from its nearest enclosing (non-global) scope — without it, assigning to a name inside a function creates a new local variable instead. `global` does the same but reaches all the way to module-level scope, skipping any intermediate enclosing function scopes.

### 21. What's the difference between positional-only, keyword-only, and regular arguments?

```python
def f(a, b, /, c, d, *, e, f):
    pass
# a, b       -> positional-only (before /)
# c, d       -> positional OR keyword
# e, f       -> keyword-only (after *)

f(1, 2, 3, d=4, e=5, f=6)  # valid
f(a=1, b=2, c=3, d=4, e=5, f=6)  # TypeError — a, b can't be passed by keyword
```

Keyword-only arguments are useful for forcing callers to name flags/options explicitly for readability; positional-only prevents callers from depending on a parameter's name as part of the API.

### 22. What is function annotation vs a docstring?

Annotations (`def f(x: int) -> int:`) describe expected types, read by tools like mypy and IDEs but not enforced at runtime. A docstring (`"""Explains what f does."""` as the first statement in the function body) is documentation accessible via `f.__doc__` or `help(f)`, describing behavior in prose rather than types.

---

## OOP in Python

### 23. How do you define a class with instance attributes and methods?

```python
class Dog:
    species = "Canis familiaris"  # class attribute — shared by all instances

    def __init__(self, name, age):
        self.name = name          # instance attribute — unique per instance
        self.age = age

    def bark(self):
        return f"{self.name} says woof!"

rex = Dog("Rex", 3)
rex.bark()  # 'Rex says woof!'
```

### 24. What is `self`, and why must it be the first parameter of instance methods?

`self` refers to the specific instance the method is called on. Python passes it explicitly (unlike some languages where `this` is implicit) — `instance.method(args)` is syntactic sugar for `Class.method(instance, args)`.

### 25. What's the difference between instance attributes and class attributes?

Class attributes are defined directly in the class body and shared by all instances (one copy). Instance attributes are set via `self.x = ...`, typically in `__init__`, and each instance has its own copy. Mutating a **mutable** class attribute through one instance affects all instances, which is a common bug source (similar to the mutable-default-argument trap).

```python
class Dog:
    tricks = []  # BAD if you intend this to be per-instance — shared across ALL Dog instances

    def add_trick(self, trick):
        self.tricks.append(trick)  # mutates the SHARED class list
```

### 26. What are `@classmethod` and `@staticmethod`, and how do they differ?

`@classmethod` receives the class itself (`cls`) as the first argument instead of an instance — commonly used for alternative constructors. `@staticmethod` receives neither `self` nor `cls` — it's just a regular function namespaced inside the class for organizational purposes.

```python
class Pizza:
    def __init__(self, toppings):
        self.toppings = toppings

    @classmethod
    def margherita(cls):
        return cls(['mozzarella', 'basil'])  # alternative constructor

    @staticmethod
    def validate_topping(topping):
        return topping in ALLOWED_TOPPINGS

Pizza.margherita()
Pizza.validate_topping('pepperoni')
```

### 27. How does inheritance work in Python, and what does `super()` do?

A class inherits attributes/methods from a base class by listing it in parentheses: `class Dog(Animal):`. `super()` gives access to the parent class's methods, commonly used in `__init__` to run the parent's setup before adding subclass-specific logic.

```python
class Animal:
    def __init__(self, name):
        self.name = name
    def speak(self):
        return f"{self.name} makes a sound"

class Dog(Animal):
    def speak(self):
        return f"{super().speak()}, specifically barks"
```

### 28. What is Method Resolution Order (MRO), and why does it matter for multiple inheritance?

MRO is the order Python searches base classes when looking up an attribute/method, computed via the **C3 linearization** algorithm. It matters because Python supports multiple inheritance (`class C(A, B):`), and MRO determines which parent's method wins if both define one with the same name. Inspect it with `ClassName.__mro__` or `ClassName.mro()`.

### 29. What are dunder (magic) methods, and name a few common ones.

Methods surrounded by double underscores that Python calls implicitly for built-in operations/syntax. `__init__` (constructor), `__str__` (informal string, used by `print()`/`str()`), `__repr__` (unambiguous string, used in the REPL/debugger), `__eq__` (`==`), `__len__` (`len()`), `__iter__`/`__next__` (iteration), `__enter__`/`__exit__` (context managers).

```python
class Point:
    def __init__(self, x, y):
        self.x, self.y = x, y
    def __repr__(self):
        return f"Point({self.x}, {self.y})"
    def __eq__(self, other):
        return self.x == other.x and self.y == other.y

print(Point(1, 2))              # Point(1, 2) — uses __repr__ (no __str__ defined)
Point(1, 2) == Point(1, 2)      # True — uses __eq__
```

### 30. What's the difference between `__str__` and `__repr__`?

`__str__` is meant for a readable, end-user-facing string (used by `print()` and `str()`). `__repr__` is meant to be unambiguous, ideally something that could recreate the object (used by the REPL, debuggers, and as the fallback if `__str__` isn't defined). Convention: always define `__repr__`; only add `__str__` if you want a different, friendlier display.

### 31. How does Python achieve "private" attributes, and how strict is it?

By convention, a single leading underscore (`_name`) signals "internal use, don't touch it from outside" — but it's not enforced. A double leading underscore (`__name`) triggers **name mangling** (`_ClassName__name`), which makes accidental access/overriding from subclasses harder but is still not true enforcement — it can be bypassed by using the mangled name directly. Python favors "we're all consenting adults here" over hard access control.

```python
class Account:
    def __init__(self):
        self.__balance = 0  # mangled to _Account__balance

a = Account()
a.__balance       # AttributeError
a._Account__balance  # 0 — still accessible, just discouraged
```

---

## Iterators, Generators & Comprehensions

### 32. What's the difference between an iterable and an iterator?

An **iterable** is anything you can call `iter()` on to get an iterator (lists, strings, dicts, etc.) — it implements `__iter__`. An **iterator** is the object that actually produces values one at a time via `__next__`, raising `StopIteration` when exhausted. Every iterator is iterable (its `__iter__` returns itself), but not every iterable is an iterator (a `list` is iterable but calling `next()` on it directly fails — you need `iter(list)` first).

```python
nums = [1, 2, 3]      # iterable
it = iter(nums)        # iterator
next(it)  # 1
next(it)  # 2
```

### 33. What is a generator function, and how does `yield` differ from `return`?

A generator function contains one or more `yield` statements; calling it doesn't run the body immediately — it returns a generator object. Each call to `next()` resumes execution from where it last paused, up to the next `yield`, preserving all local state in between. `return` inside a generator just raises `StopIteration` (ending iteration), rather than returning a normal value to a direct caller.

```python
def count_up_to(n):
    i = 1
    while i <= n:
        yield i
        i += 1

gen = count_up_to(3)
next(gen)  # 1
next(gen)  # 2
next(gen)  # 3
next(gen)  # StopIteration
```

### 34. Why use a generator instead of returning a list?

Generators are **lazy** — they produce one value at a time on demand instead of building the entire sequence in memory up front. This matters for large or infinite sequences (reading huge files line by line, generating an unbounded stream of values) where materializing a full list would waste memory or never finish.

```python
def infinite_counter():
    i = 0
    while True:
        yield i
        i += 1

# never materializes the whole (infinite) sequence in memory
counter = infinite_counter()
[next(counter) for _ in range(5)]  # [0, 1, 2, 3, 4]
```

### 35. What are list, dict, and set comprehensions?

Concise syntax for building a collection by transforming/filtering an iterable in a single expression, generally more readable and slightly faster than an equivalent explicit loop with `.append()`.

```python
squares = [x**2 for x in range(5)]              # list comprehension: [0, 1, 4, 9, 16]
evens = [x for x in range(10) if x % 2 == 0]     # with filter: [0, 2, 4, 6, 8]
squares_dict = {x: x**2 for x in range(5)}       # dict comprehension: {0:0, 1:1, 2:4, ...}
unique_lens = {len(w) for w in ['a', 'bb', 'cc']}# set comprehension: {1, 2}
```

### 36. What is a generator expression, and how does it differ from a list comprehension?

Same syntax as a list comprehension but with parentheses instead of brackets — it's lazy, producing values on demand instead of building the whole list in memory immediately.

```python
squares_list = [x**2 for x in range(1000000)]   # builds the full list in memory now
squares_gen = (x**2 for x in range(1000000))    # generator — computes each value only when iterated
sum(x**2 for x in range(1000000))               # memory-efficient — no intermediate list ever built
```

### 37. What does `yield from` do?

It delegates iteration to a sub-generator/sub-iterable, yielding each of its values in turn — shorthand for looping over the sub-iterable and yielding each item manually. Commonly used to flatten nested generators or compose generator pipelines.

```python
def inner():
    yield 1
    yield 2

def outer():
    yield from inner()
    yield 3

list(outer())  # [1, 2, 3]
```

### 38. What is `itertools`, and name a couple of commonly used functions.

A standard library module of fast, memory-efficient iterator building blocks. Common ones: `itertools.chain(a, b)` (iterate multiple iterables as one), `itertools.groupby` (group consecutive equal elements), `itertools.product` (cartesian product), `itertools.count()` (infinite counter), `itertools.islice` (slice an iterator without materializing it).

```python
from itertools import chain
list(chain([1, 2], [3, 4]))  # [1, 2, 3, 4]
```

---

## Decorators

### 39. What is a decorator, and what problem does it solve?

A decorator is a function that takes another function (or class) and returns a modified/wrapped version of it — used to add cross-cutting behavior (logging, timing, caching, access control) without changing the original function's code.

```python
def logger(func):
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__}")
        return func(*args, **kwargs)
    return wrapper

@logger
def greet(name):
    return f"Hello, {name}"

greet("Ana")  # prints "Calling greet", returns "Hello, Ana"
```

`@logger` above `def greet` is just sugar for `greet = logger(greet)`.

### 40. Why should decorators use `functools.wraps`?

Without it, the wrapped function's `__name__`, `__doc__`, and other metadata get replaced by the wrapper's — breaking introspection, debugging output, and tools that rely on function identity (like some testing frameworks).

```python
from functools import wraps

def logger(func):
    @wraps(func)  # preserves greet.__name__ == 'greet' instead of 'wrapper'
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs)
    return wrapper
```

### 41. How do you write a decorator that accepts its own arguments?

You need an extra layer of nesting — a function that takes the decorator's arguments and returns the actual decorator.

```python
def repeat(times):
    def decorator(func):
        def wrapper(*args, **kwargs):
            for _ in range(times):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator

@repeat(times=3)
def greet():
    print("Hi")

greet()  # prints "Hi" three times
```

### 42. What are some commonly used built-in decorators?

`@property` (turns a method into a computed attribute), `@staticmethod`/`@classmethod` (see Q26), `@functools.lru_cache` (memoizes a function's return value based on its arguments), `@functools.wraps` (preserves metadata when writing decorators, see Q40).

```python
from functools import lru_cache

@lru_cache(maxsize=None)
def fib(n):
    if n < 2: return n
    return fib(n - 1) + fib(n - 2)  # memoized — avoids exponential recomputation
```

---

## Context Managers

### 43. What is a context manager, and what problem does the `with` statement solve?

A context manager guarantees setup/teardown code runs even if an exception occurs in between — most commonly used for resource cleanup (closing files, releasing locks, closing DB connections). `with` calls `__enter__` on entry and `__exit__` on exit (even during an exception), so you don't have to remember a manual `try/finally`.

```python
with open('file.txt') as f:
    data = f.read()
# f.close() is called automatically, even if read() raised an exception
```

### 44. How do you write a custom context manager using a class?

Implement `__enter__` (setup, returns the value bound by `as`) and `__exit__` (cleanup; return `True` to suppress an exception, `False`/`None` to let it propagate).

```python
class Timer:
    def __enter__(self):
        self.start = time.time()
        return self
    def __exit__(self, exc_type, exc_value, traceback):
        print(f"Elapsed: {time.time() - self.start:.2f}s")
        return False  # don't suppress exceptions

with Timer():
    do_something_slow()
```

### 45. How do you write a context manager using `@contextmanager` instead of a class?

`contextlib.contextmanager` turns a generator function into a context manager — code before `yield` is the setup (`__enter__`), the `yield`ed value is what's bound by `as`, and code after `yield` is the teardown (`__exit__`).

```python
from contextlib import contextmanager

@contextmanager
def timer():
    start = time.time()
    try:
        yield
    finally:
        print(f"Elapsed: {time.time() - start:.2f}s")  # always runs, even on exception

with timer():
    do_something_slow()
```

---

## Error Handling

### 46. How does exception handling work in Python?

```python
try:
    risky_operation()
except ValueError as e:
    print(f"Bad value: {e}")
except (TypeError, KeyError) as e:  # catch multiple types
    print(f"Type/key issue: {e}")
else:
    print("ran only if no exception was raised")
finally:
    print("always runs, exception or not")
```

### 47. What's the difference between `except Exception` and a bare `except:`?

`except Exception:` catches (almost) all standard exceptions but deliberately excludes things like `SystemExit` and `KeyboardInterrupt`, which inherit directly from `BaseException` — so `Ctrl+C` and `sys.exit()` still work as expected. A bare `except:` catches literally everything, including those, which can make a program impossible to interrupt or cleanly exit. Prefer `except Exception:` (or, better, a specific exception type) over a bare `except:`.

### 48. How do you define and raise a custom exception?

```python
class InsufficientFundsError(Exception):
    def __init__(self, balance, amount):
        super().__init__(f"Cannot withdraw {amount}, balance is {balance}")
        self.balance = balance
        self.amount = amount

def withdraw(balance, amount):
    if amount > balance:
        raise InsufficientFundsError(balance, amount)
```

### 49. What does `raise ... from ...` do, and why use it?

It explicitly chains a new exception to the one that caused it, preserving both tracebacks for debugging (`__cause__`). Without it, catching an exception and raising a new one inside the `except` block still shows both (as `__context__`), but `from` makes the causal relationship explicit and intentional rather than implicit.

```python
try:
    parse_config()
except ValueError as e:
    raise ConfigError("Invalid config file") from e
```

### 50. What is the `else` clause on a `try` block for, and how does it differ from just putting code after `try`?

Code in `else` only runs if the `try` block completed **without raising an exception**. It's different from just appending code after the `try/except` block because that code would also run even if an exception in the `try` was caught and handled — `else` explicitly means "the happy path only." It's mainly used to avoid accidentally catching exceptions raised by code that doesn't actually need the `try`'s protection.

---

## The GIL & Concurrency

### 51. What is the GIL (Global Interpreter Lock)?

A mutex in CPython that allows only **one thread to execute Python bytecode at a time**, even on a multi-core machine. It exists because CPython's memory management (reference counting) isn't thread-safe by default, and the GIL is the simplest way to make it safe without requiring fine-grained locks everywhere.

### 52. Does the GIL mean Python can't use multiple CPU cores at all?

Not entirely — the GIL only blocks *Python bytecode* execution across threads. I/O operations (file reads, network calls) and many C-extension operations (like NumPy's array math) **release the GIL** while they run, so threads genuinely overlap during I/O-bound work. For CPU-bound pure-Python work, though, threads don't give real parallelism — you need `multiprocessing` (separate processes, separate GILs) instead.

### 53. `threading` vs `multiprocessing` — when do you use each?

Use **`threading`** for I/O-bound work (network requests, file I/O, waiting on external services) — threads are lightweight and the GIL releases during I/O waits, so you get real concurrency. Use **`multiprocessing`** for CPU-bound work (heavy computation) — each process gets its own Python interpreter and GIL, giving true parallelism across cores, at the cost of higher memory use and the need to serialize data passed between processes.

```python
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor

# I/O-bound: threads
with ThreadPoolExecutor() as executor:
    results = executor.map(download_url, urls)

# CPU-bound: processes
with ProcessPoolExecutor() as executor:
    results = executor.map(cpu_heavy_computation, data_chunks)
```

### 54. What is a race condition, and how do you prevent one in Python?

A race condition happens when multiple threads read and write shared state without coordination, producing a result that depends on unpredictable timing. Prevent it with a `threading.Lock` (or `RLock`) around the critical section that reads-then-writes shared state.

```python
import threading
counter = 0
lock = threading.Lock()

def increment():
    global counter
    with lock:          # only one thread executes this block at a time
        counter += 1
```

### 55. What is a deadlock?

A situation where two or more threads/processes are each waiting on a resource the other holds, so none of them can proceed. Classic cause: acquiring multiple locks in inconsistent order across different threads. Avoid by always acquiring locks in a consistent global order, or using timeouts on lock acquisition.

### 56. What does `concurrent.futures` provide over raw `threading`/`multiprocessing`?

A higher-level, unified API (`ThreadPoolExecutor`, `ProcessPoolExecutor`) for submitting work and getting back `Future` objects, instead of manually managing `Thread`/`Process` objects, queues, and joins. `executor.map()` and `executor.submit()` handle pooling and result collection for you.

### 57. What is multiprocessing's overhead compared to threading, and why?

Each process has its own memory space and its own Python interpreter — spawning a process is heavier than spawning a thread, and passing data between processes requires **serialization** (pickling) since they don't share memory directly. This overhead is why `multiprocessing` is worth it mainly for CPU-bound work substantial enough to outweigh the process-startup and serialization cost.

---

## Async/Await (asyncio)

### 58. What is `asyncio`, and how does it differ from `threading`?

`asyncio` provides **single-threaded cooperative concurrency** — instead of the OS switching between threads preemptively, coroutines voluntarily yield control (at `await` points) back to an event loop, which then runs another ready coroutine. It avoids thread-switching overhead and race conditions on shared state (since only one coroutine runs at a time), but a coroutine that never `await`s anything (or does CPU-heavy blocking work) will block the entire event loop.

### 59. What's the difference between a regular function and a coroutine function (`async def`)?

Calling an `async def` function doesn't run its body immediately — it returns a coroutine object, which must be awaited (or scheduled via `asyncio.create_task`/`run`) to actually execute.

```python
async def fetch_data():
    await asyncio.sleep(1)
    return "data"

coro = fetch_data()       # doesn't run yet — just creates a coroutine object
result = await coro        # now it runs, pausing at `await asyncio.sleep(1)`
```

### 60. How do you run multiple coroutines concurrently?

```python
import asyncio

async def fetch(url):
    await asyncio.sleep(1)  # simulated I/O
    return f"data from {url}"

async def main():
    # sequential — takes ~3 seconds total
    for url in ['a', 'b', 'c']:
        await fetch(url)

    # concurrent — takes ~1 second total
    results = await asyncio.gather(fetch('a'), fetch('b'), fetch('c'))

asyncio.run(main())
```

### 61. What is `asyncio.create_task`, and how does it differ from directly `await`ing a coroutine?

`asyncio.create_task(coro)` schedules a coroutine to start running concurrently in the background (on the event loop) and returns immediately with a `Task` handle — the coroutine starts executing without you having to `await` it right away. Directly `await`ing a coroutine runs it and blocks the current coroutine until it finishes before moving to the next line.

```python
async def main():
    task = asyncio.create_task(fetch('a'))  # starts running now, in the background
    await do_other_work()                    # runs concurrently with the fetch
    result = await task                      # wait for it to finish if it hasn't already
```

### 62. What happens if you call a blocking (synchronous) function inside an `async def` coroutine?

It **blocks the entire event loop** — since `asyncio` is single-threaded cooperative concurrency, a synchronous call like `time.sleep()` or a blocking DB driver call doesn't yield control back, so no other coroutine can run until it finishes. Use the `async` equivalent (`asyncio.sleep`, an async DB driver) or run the blocking call in a thread pool via `asyncio.to_thread()` / `loop.run_in_executor()`.

```python
async def bad():
    time.sleep(5)  # blocks the ENTIRE event loop for 5 seconds — nothing else can run

async def good():
    await asyncio.sleep(5)  # yields control — other coroutines can run during this wait
```

### 63. What does `asyncio.gather` do, and how does it handle errors compared to `asyncio.wait`?

`asyncio.gather(*coros)` runs coroutines concurrently and returns their results in the same order once all complete — by default, if one raises, `gather` immediately propagates that exception (though other tasks keep running unless cancelled). `asyncio.wait` returns two sets (`done`, `pending`) instead of ordered results and requires manually inspecting each task for exceptions, giving more granular control at the cost of more boilerplate.

---

## Memory Management

### 64. How does CPython manage memory?

Primarily via **reference counting** — every object tracks how many references point to it, and it's deallocated immediately once that count hits zero. This is supplemented by a **generational garbage collector** that detects and cleans up reference cycles (objects referencing each other) that reference counting alone can't free.

### 65. What is a reference cycle, and why can't reference counting alone free it?

A reference cycle is when two or more objects reference each other (directly or indirectly), so their reference counts never reach zero even if nothing outside the cycle refers to them. Python's generational garbage collector (in the `gc` module) periodically scans for such unreachable cycles and collects them.

```python
import gc
class Node:
    def __init__(self):
        self.other = None

a, b = Node(), Node()
a.other, b.other = b, a  # cycle: a -> b -> a
del a, b                  # neither refcount hits 0 — the cycle keeps them "alive" until gc runs
```

### 66. What is `sys.getrefcount()`, and what's a common gotcha when using it?

It returns the reference count of an object. The gotcha: calling `sys.getrefcount(obj)` itself creates a temporary reference to pass `obj` as an argument, so the reported count is always at least 1 higher than you might expect.

### 67. What are `__slots__`, and why would you use them?

Defining `__slots__` on a class tells Python to allocate fixed storage for a specific set of attributes instead of giving each instance a dynamic `__dict__` — this reduces per-instance memory overhead and slightly speeds up attribute access, at the cost of no longer being able to add arbitrary new attributes at runtime.

```python
class Point:
    __slots__ = ('x', 'y')
    def __init__(self, x, y):
        self.x, self.y = x, y

p = Point(1, 2)
p.z = 3  # AttributeError — __slots__ doesn't allow undeclared attributes
```

### 68. What are common causes of memory "leaks" in Python, given that it has garbage collection?

Reference cycles involving objects with `__del__` methods (historically uncollectable before Python 3.4, now handled but can still delay collection); global caches/lists that grow unbounded; closures or callbacks that keep a reference to a large object alive longer than intended; and C extensions that manage their own memory outside Python's tracking.

---

## Modules & Packaging

### 69. What's the difference between a module and a package?

A **module** is a single `.py` file. A **package** is a directory containing an `__init__.py` file (making it importable as a namespace) plus one or more modules/sub-packages — it lets you organize related modules under a common namespace (e.g. `myapp.utils.strings`).

### 70. What does `if __name__ == "__main__":` do, and why is it used?

`__name__` is set to `"__main__"` when a file is run directly, but to the module's actual name when it's imported elsewhere. This guard lets a file define reusable functions/classes AND have script-only code (e.g. a CLI entry point or test snippet) that only runs when executed directly, not when imported.

```python
def main():
    print("running as a script")

if __name__ == "__main__":
    main()  # only runs via `python this_file.py`, not on `import this_file`
```

### 71. What's the difference between an absolute and a relative import?

Absolute imports specify the full path from the project's top-level package (`from myapp.utils import helpers`). Relative imports use dots to reference modules relative to the current module's position in the package (`from . import helpers`, `from ..models import User`) — relative imports only work inside a package, not in a standalone script.

### 72. What are virtual environments, and why are they necessary?

A virtual environment (`venv`, `virtualenv`) is an isolated Python installation with its own `site-packages` directory, so a project's dependencies (and their specific versions) don't conflict with other projects' dependencies or the system-wide Python installation.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 73. What's the difference between `pip`, `requirements.txt`, and a lock file (like `poetry.lock`/`Pipfile.lock`)?

`pip` is the package installer. `requirements.txt` lists dependencies, often with loose version constraints (`django>=4.0`) — reproducibility isn't guaranteed since a fresh install could pull a newer compatible version. A lock file pins **exact** resolved versions of every dependency (including transitive ones), guaranteeing the same environment across machines/deploys.

### 74. What is `__init__.py` for, and is it still required in modern Python?

It marks a directory as a regular package and can run initialization code or control what's exposed via `from package import *` (using `__all__`). Since Python 3.3, **namespace packages** (directories without `__init__.py`) are also importable, but an explicit `__init__.py` is still the common/recommended approach for most application code since it's more predictable and lets you control the package's public API.

---

## Standard Library Essentials

### 75. What's the difference between `json.dumps`/`json.loads` and `json.dump`/`json.load`?

The versions without a trailing `s` (`dump`/`load`) work directly with a file object; the versions with the `s` (`dumps`/`loads`, "dump/load string") work with an in-memory string.

```python
import json
json.dumps({'a': 1})        # '{"a": 1}' — dict to string
json.loads('{"a": 1}')      # {'a': 1}   — string to dict
with open('data.json', 'w') as f:
    json.dump({'a': 1}, f)  # writes directly to the file
```

### 76. What does the `datetime` module provide, and what's the difference between naive and aware datetimes?

`datetime` provides date/time representation and arithmetic. A **naive** datetime has no timezone information attached — comparing or arithmetic between naive datetimes assumes they're in the same (unspecified) zone, a common source of bugs. An **aware** datetime carries explicit timezone info (`tzinfo`), making comparisons across timezones correct and unambiguous. Best practice: store/process datetimes as timezone-aware (UTC) internally, convert to local time only for display.

```python
from datetime import datetime, timezone
naive = datetime.now()                  # no timezone info — ambiguous
aware = datetime.now(timezone.utc)      # explicit UTC — unambiguous
```

### 77. What is `pathlib`, and why is it preferred over `os.path` string manipulation?

`pathlib.Path` represents filesystem paths as objects with methods (`.exists()`, `.is_file()`, `.parent`, `/` for joining) instead of manipulating raw strings with `os.path.join`/`os.path.split` — it's more readable, cross-platform (handles `/` vs `\` automatically), and less error-prone.

```python
from pathlib import Path
p = Path('data') / 'files' / 'input.txt'   # joins with the right separator per OS
p.exists()
p.parent   # Path('data/files')
```

### 78. What does `collections.Counter` do?

A dict subclass specialized for counting hashable items — it tallies occurrences and offers convenience methods like `.most_common(n)`.

```python
from collections import Counter
c = Counter(['a', 'b', 'a', 'c', 'a'])
print(c)                # Counter({'a': 3, 'b': 1, 'c': 1})
print(c.most_common(1)) # [('a', 3)]
```

### 79. What does the `logging` module provide over just using `print()`?

Configurable severity **levels** (`DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`) so verbosity can be tuned without code changes, structured output (timestamps, module name, line number), multiple output destinations (**handlers** — file, console, remote log service) simultaneously, and the ability to turn logging off/on or redirect it per-module without touching call sites. `print()` gives none of this and is generally inappropriate for anything beyond quick local debugging.

---

## Testing

### 80. What's the difference between `unittest` and `pytest`?

`unittest` is Python's built-in test framework, class-based (tests are methods on a `TestCase` subclass), inspired by JUnit. `pytest` is a third-party framework that supports plain functions (no boilerplate class needed), a more flexible fixture system, plain `assert` statements (with detailed introspection on failure) instead of `self.assertEqual(...)`, and a large plugin ecosystem — it's the de facto standard in most modern Python codebases.

```python
# unittest
import unittest
class TestMath(unittest.TestCase):
    def test_add(self):
        self.assertEqual(1 + 1, 2)

# pytest
def test_add():
    assert 1 + 1 == 2
```

### 81. What are pytest fixtures, and what problem do they solve?

Fixtures are reusable setup/teardown functions injected into test functions as arguments (declared with `@pytest.fixture`) — they solve the problem of repeating setup code (DB connections, test data, temp files) across many tests, with automatic cleanup via `yield`.

```python
import pytest

@pytest.fixture
def db_connection():
    conn = create_test_db()
    yield conn          # provided to the test
    conn.close()          # teardown, runs after the test finishes

def test_query(db_connection):
    assert db_connection.query("SELECT 1") == 1
```

### 82. How do you mock a function or object in a Python test?

`unittest.mock` (built into the standard library, usable with either `unittest` or `pytest`) lets you replace a real dependency with a fake that records calls and returns controlled values — `Mock()`/`MagicMock()` for a generic stand-in, `patch()` to temporarily replace an object/function for the duration of a test.

```python
from unittest.mock import patch

def get_price(): return external_api.fetch_price()

@patch('mymodule.external_api.fetch_price', return_value=42)
def test_get_price(mock_fetch):
    assert get_price() == 42
    mock_fetch.assert_called_once()
```

### 83. What's the difference between a unit test, an integration test, and parametrized tests?

A **unit test** isolates a single function/class, mocking its dependencies. An **integration test** exercises multiple real components together (e.g. a function plus a real test database). **Parametrized tests** (`@pytest.mark.parametrize`) run the same test logic against multiple input/output pairs without duplicating the test body.

```python
import pytest

@pytest.mark.parametrize("a, b, expected", [(1, 1, 2), (2, 3, 5), (0, 0, 0)])
def test_add(a, b, expected):
    assert a + b == expected
```

---

## Web Frameworks (Flask / Django / FastAPI)

### 84. Flask vs Django — what are the main philosophical differences?

Flask is a **micro-framework**: minimal core (routing, request/response), everything else (ORM, auth, admin panel) is an opt-in extension — flexible but requires more decisions. Django is a **batteries-included framework**: ships with an ORM, admin panel, auth system, and templating out of the box, following a more opinionated "the Django way" — faster to bootstrap a full app, less flexible to deviate from its conventions.

### 85. What is FastAPI, and what does it add over Flask?

FastAPI is a modern, **async-first** framework built on type hints — request/response bodies are declared as Pydantic models, which gives automatic request validation, serialization, and auto-generated OpenAPI/Swagger docs for free. It's built on Starlette (ASGI) and generally outperforms Flask's WSGI-based synchronous model for I/O-bound workloads, since it natively supports `async def` route handlers.

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class Item(BaseModel):
    name: str
    price: float

@app.post("/items")
async def create_item(item: Item):  # body auto-validated against Item's schema
    return {"name": item.name, "price": item.price}
```

### 86. What's the difference between WSGI and ASGI?

**WSGI** (Web Server Gateway Interface) is the traditional synchronous Python web server interface — one thread/process handles one request at a time, blocking on I/O. **ASGI** (Asynchronous Server Gateway Interface) is its async successor, supporting `async def` handlers, WebSockets, and long-lived connections, allowing a single worker to handle many concurrent I/O-bound requests without blocking. Flask/Django (classic) are WSGI; FastAPI/Starlette and Django's async views are ASGI.

### 87. What is Django's ORM, and how do you define a model?

Django's ORM maps Python classes to database tables — you define a `models.Model` subclass with fields, and Django generates the SQL schema (via migrations) and query API automatically.

```python
from django.db import models

class Article(models.Model):
    title = models.CharField(max_length=200)
    published_at = models.DateTimeField(auto_now_add=True)

Article.objects.filter(title__icontains="python")  # generates a SQL SELECT ... WHERE title LIKE ...
```

### 88. What is middleware in a Python web framework, and give an example use case?

A function/class that wraps request handling, running code before and/or after the actual view/route handler — used for cross-cutting concerns like authentication, logging, CORS headers, or request timing, without duplicating that logic in every handler.

```python
# Flask example
@app.before_request
def log_request():
    print(f"{request.method} {request.path}")
```

### 89. What is dependency injection in FastAPI, and how does `Depends` work?

FastAPI's `Depends` lets a route handler declare a dependency (a function or class) that FastAPI automatically calls and injects the result of — commonly used for shared logic like DB session creation, auth/current-user extraction, or pagination parameters, without repeating that setup in every route.

```python
from fastapi import Depends

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

@app.get("/items")
async def list_items(db = Depends(get_db)):
    return db.query(Item).all()
```

### 90. How do you handle request validation errors in these frameworks?

FastAPI validates automatically via Pydantic models and returns a `422 Unprocessable Entity` with a detailed error body if validation fails — no manual code needed. Flask/Django require manual validation (or a library like `marshmallow`/Django REST Framework serializers) and manually returning an error response on failure.

---

## Databases & ORMs

### 91. What is an ORM, and what trade-off does it involve?

An Object-Relational Mapper lets you interact with a database using Python objects/classes instead of writing raw SQL — it speeds up development, reduces SQL-injection risk (parameterized queries by default), and abstracts differences between database engines. Trade-off: it can generate inefficient queries for complex operations (see Q92) and adds an abstraction layer that can obscure what's actually happening at the SQL level.

### 92. What is the N+1 query problem, and how do you fix it with an ORM?

Fetching a list of parent objects (1 query), then looping over them and separately querying each one's related objects (N more queries) — instead of one efficient join/batch query. Fixed with **eager loading**: `select_related` (SQL join, for one-to-one/foreign key) or `prefetch_related` (separate batched query, for many-to-many/reverse foreign key) in Django; `joinedload`/`selectinload` in SQLAlchemy.

```python
# BAD — N+1: one query for all books, then one more query PER book for its author
for book in Book.objects.all():
    print(book.author.name)  # separate query each iteration

# GOOD — one join query up front
for book in Book.objects.select_related('author'):
    print(book.author.name)  # no extra query — already fetched
```

### 93. What is a database transaction, and how do you use one in Python?

A transaction groups multiple database operations so they either **all** succeed (commit) or **all** roll back together if any fail — preventing partial/inconsistent writes. Most Python DB libraries/ORMs support it as a context manager.

```python
from django.db import transaction

with transaction.atomic():
    account_a.balance -= 100
    account_a.save()
    account_b.balance += 100
    account_b.save()
    # if anything raises inside this block, BOTH saves are rolled back
```

### 94. SQLAlchemy Core vs SQLAlchemy ORM — what's the difference?

**Core** is a lower-level SQL expression toolkit — you build queries against explicit `Table` objects, closer to writing SQL but in Python, with full control over the generated query. The **ORM** layer sits on top of Core, mapping Python classes to tables (similar to Django's ORM) for a more object-oriented style, at the cost of some directness/control over the exact SQL generated.

---

## "Explain the Output" Trick Questions

### 95. Why does this print `[1, 2, 3]` twice as a shared list, not two separate lists?

```python
def add_item(item, bucket=[]):
    bucket.append(item)
    return bucket

print(add_item(1))  # [1]
print(add_item(2))  # [1, 2] — same list object reused across calls!
```
Default argument values are evaluated once at function definition time, not per call — see Q17.

### 96. What does this print, and why?

```python
a = [1, 2, 3]
b = a
b.append(4)
print(a)  # [1, 2, 3, 4] — a and b point to the SAME list object
```
Assignment (`b = a`) doesn't copy a list — it binds a second name to the same object in memory.

### 97. Why does this loop print `2 2 2` instead of `0 1 2`?

```python
funcs = []
for i in range(3):
    funcs.append(lambda: i)

print([f() for f in funcs])  # [2, 2, 2] — NOT [0, 1, 2]
```
The lambda closes over the variable `i` itself, not its value at creation time — by the time the lambdas are called, the loop has finished and `i` is `2` for all of them. Fix: capture the value with a default argument, `lambda i=i: i`.

### 98. What's the output, and why does `is` behave this way for small integers?

```python
a = 256
b = 256
print(a is b)  # True — CPython caches small integers (-5 to 256)

c = 257
d = 257
print(c is d)  # False (usually) — outside the cached range, these are separate objects
```
This is a CPython implementation detail (integer interning), not a language guarantee — never rely on `is` for numeric equality; use `==`.

### 99. What does this print?

```python
print(0.1 + 0.2 == 0.3)  # False
print(0.1 + 0.2)         # 0.30000000000000004
```
Floating-point numbers use binary representation, which can't exactly represent most decimal fractions — this is a property of IEEE 754 floats, not specific to Python. Use `math.isclose(0.1 + 0.2, 0.3)` for float comparisons, or `decimal.Decimal` for exact decimal arithmetic (e.g. money).

### 100. Why does modifying a list while iterating over it produce unexpected results?

```python
nums = [1, 2, 3, 4, 5]
for n in nums:
    if n % 2 == 0:
        nums.remove(n)
print(nums)  # [1, 3, 5] — looks right here, but is NOT reliable in general
```
Removing an item shifts all subsequent elements down one index, but the iterator's internal index keeps advancing — so it can skip elements right after a removal. Safe fix: iterate over a copy (`for n in nums[:]`) or build a new list with a comprehension (`[n for n in nums if n % 2 != 0]`).

---

## Performance & Tooling

### 101. How do you profile a slow Python function?

`cProfile` (built-in) gives per-function call counts and cumulative time; `line_profiler` gives per-line timing within a function for more granular hotspot detection. Start broad (`cProfile`) to find the slow function, then go granular (`line_profiler`) on that specific function.

```python
import cProfile
cProfile.run('slow_function()')
```

### 102. What is `timeit`, and why use it instead of manually timing with `time.time()`?

`timeit` runs a snippet many times in a loop and reports the best/average time, controlling for common measurement noise (GC pauses, other process activity) that a single manual `time.time()` measurement wouldn't average out.

```python
import timeit
timeit.timeit('"-".join(str(n) for n in range(100))', number=10000)
```

### 103. What's the difference between CPython, PyPy, and other Python implementations?

**CPython** is the reference implementation (written in C) and what "Python" means by default — it's what has the GIL. **PyPy** is an alternative implementation with a **JIT (Just-In-Time) compiler**, often significantly faster for long-running, CPU-bound pure-Python code, at the cost of sometimes-imperfect C-extension compatibility. Others (Jython/JVM, IronPython/.NET) exist for specific interop use cases but are far less common today.

### 104. What are Python wheels, and why do they matter for installation speed?

A **wheel** (`.whl`) is a pre-built binary package format — installing one just unpacks files, whereas installing from a source distribution (`.tar.gz`) may require compiling C extensions locally at install time (slow, and requires a build toolchain). Wheels make `pip install` fast and don't require the target machine to have a compiler.

### 105. What tools do you commonly use for linting/formatting/type-checking a Python codebase?

`ruff` or `flake8`/`pylint` for linting (style, unused imports, common bugs), `black` for auto-formatting (opinionated, no configuration debates), `mypy` or `pyright` for static type checking against type hints, and `isort` for import ordering (often subsumed by `ruff` today).

---

## Must-Know Questions Checklist

### 1. Explain mutable default arguments and why they're a classic bug

### 2. `is` vs `==`, and why `is` is risky for small-integer comparisons

### 3. What's the GIL, and when does it NOT prevent real parallelism?

### 4. `threading` vs `multiprocessing` — how do you choose?

### 5. Generator vs list — when do you reach for `yield`?

### 6. Walk through writing a decorator, including why `functools.wraps` matters

### 7. How does a context manager work, both as a class and via `@contextmanager`?

### 8. `@classmethod` vs `@staticmethod` vs instance method

### 9. What causes the N+1 query problem, and how do you fix it in an ORM?

### 10. `asyncio` vs `threading` — what kind of workload is each suited for?

### 11. What's a reference cycle, and how does Python eventually clean it up?

### 12. Why does floating-point arithmetic produce `0.1 + 0.2 != 0.3`?

### 13. Flask vs Django vs FastAPI — how do you choose for a new project?

### 14. What's the difference between shallow copy and deep copy?

### 15. Explain the classic "closures in a loop" bug in Python and how to fix it
