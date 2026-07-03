# Interview Questions

A collection of technical interview Q&A for a Senior Full-Stack role, organized as one file per stack. It started as personal prep notes and is shared here in case it helps anyone else studying for the same kind of interviews. Every question is written to be answerable out loud in under 2 minutes, with a code example where it helps.

**Each file is fully self-contained** — the stacks are separate on purpose. If you're only interviewing for a Python backend role, open `python.md` and ignore the rest; you don't need to read this whole repo front to back to get value out of one piece of it.

## Files

| File | Topics covered | Questions | Checklist |
|---|---|---|---|
| [`javascript.md`](javascript.md) | Scope/closures/`this`, prototypes, equality & coercion, promises/async, modules, array & object methods, destructuring, functional concepts, classes, TypeScript, testing | 108 | 9 |
| [`nodejs.md`](nodejs.md) | Event loop internals, callbacks, error handling, streams, memory management, multi-threading (`worker_threads`/`cluster`), the `fs` module, Node-flavored system design | 105 | 11 |
| [`react.md`](react.md) | JSX, hooks (`useState`/`useEffect`/custom hooks), rendering & reconciliation, performance, Context, state management (Redux/Zustand), forms, routing, error boundaries, React 18/19, data fetching, testing, accessibility | 101 | 18 |
| [`python.md`](python.md) | Core language & typing, data structures, OOP, generators/decorators/context managers, error handling, the GIL & concurrency, `asyncio`, memory management, packaging, Flask/Django/FastAPI, ORMs | 105 | 15 |
| [`system_design.md`](system_design.md) | Scalability fundamentals, load balancing, caching, SQL vs NoSQL, replication & sharding, CAP theorem, message queues, microservices, API design, rate limiting, consistent hashing, "design X" walkthroughs | 103 | 14 |
| [`oop_solid_design_patterns.md`](oop_solid_design_patterns.md) | OOP pillars, SOLID principles, all 23 GoF design patterns (creational/structural/behavioral) with the problem each solves and a TypeScript example, KISS/DRY/YAGNI, Object Calisthenics' 9 rules | 74 | 18 |
| [`php.md`](php.md) | Core language & type juggling, arrays/strings, closures, OOP specifics (traits, late static binding, enums, readonly), namespaces/autoloading/Composer, modern PHP 8.x features, PDO, Laravel & Symfony, PHPUnit, security, performance | 107 | 14 |

`javascript.md` and `nodejs.md` were originally one combined file, split apart since JS-the-language and Node-the-runtime are different enough to study separately — each links to the other for anything that sits on the boundary.

## How each file is organized

- An **Index** at the top links to every section in the file — click through instead of scrolling.
- A **Github repositories** section lists a few well-known public interview-question repos for that stack, for cross-checking against other sources.
- Each concept is a numbered `### N. Question?` heading followed by its answer, so questions show up in any Markdown outline/TOC view, not just as bold text buried in a paragraph.
- Every file ends with a **Must-Know Questions Checklist** — a condensed list to run through the night before an interview without re-reading the whole file.

## Contributing

Just left an interview and got asked something that isn't in here? Noticed a question missing? **Open a PR.** That's the whole point of keeping this in the open — it stays useful for you next time and for whoever else finds it.

- Add the missing question (with an answer, and a code example if it helps) to the relevant stack file.
- Fix or improve an existing answer if it's outdated or unclear.
- Add a new stack file entirely if you're prepping for something not covered yet (Go, SQL, AWS, etc.).

Just follow the existing `### N. Question?` style already used in whichever file you're editing. A rough-but-correct PR is more useful than no PR at all.
