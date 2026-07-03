# Node.js — Interview Q&A

> Every concept a recruiter/technical interviewer can ask about Node.js, for a Senior Full-Stack role. Each question should be answerable out loud in under 2 minutes, with a code example if it helps. For core JavaScript language concepts (closures, `this`, prototypes, promises, classes, etc.), see `javascript.md`.

---

## Index

- [Github repositories](#github-repositories)
- [NodeJS Roadmap](#nodejs-roadmap)
- [Execution Model & Event Loop](#execution-model--event-loop) (Q1–7)
- [Callbacks](#callbacks) (Q30–31)
- [Error Handling](#error-handling) (Q46–49)
- [Node.js Specifics](#nodejs-specifics) (Q50–56)
- [Memory Management & Performance](#memory-management--performance) (Q57–60)
- [System Design / Architecture (Node-flavored)](#system-design--architecture-node-flavored) (Q72–76)
- [Node.js Fundamentals — Additional Concepts](#nodejs-fundamentals--additional-concepts) (Q102–118, 138–149, 152–153)
- [Multi-Threading in Node.js](#multi-threading-in-nodejs) (Q154–166)
- [Working with Files in Node.js](#working-with-files-in-nodejs) (Q167–180)
- [Streams](#streams) (Q181–198)
- [Must-Know Questions Checklist](#must-know-questions-checklist)

---

## Github repositories

### NodeJS

- https://github.com/rahuljindal1/node-interview-questions
- https://github.com/Mohamed-Hashem/nodejs-interview-questions
- https://gist.github.com/paulfranco/9f88a2879b7b7d88de5d1921aef2093b
- https://github.com/Devinterview-io/node-interview-questions

---

## NodeJS Roadmap

- https://roadmap.sh/nodejs

---

### Links

- https://www.geeksforgeeks.org/node-js/nodejs/
- https://www.geeksforgeeks.org/node-js/node-interview-questions-and-answers/

---

## Execution Model & Event Loop

### 1. Is JavaScript single-threaded? How does Node handle concurrency then?

Yes — JS has one call stack, executing synchronous code LIFO. Concurrency comes from the **event loop**: async operations (timers, I/O, network) are delegated to the runtime (browser APIs or, in Node, **libuv**), and their callbacks are queued to run on the single thread once it's free. Objects live on the **heap**; execution context lives on the **call stack**.

### 2. Walk me through the Node event loop phases.

libuv cycles through phases each tick:

```
   ┌───────────────────────────┐
┌─>│           timers          │  setTimeout, setInterval
│  ├───────────────────────────┤
│  │     pending callbacks     │  I/O callbacks deferred to next loop
│  ├───────────────────────────┤
│  │       idle, prepare       │  internal
│  ├───────────────────────────┤
│  │           poll            │  retrieve new I/O events
│  ├───────────────────────────┤
│  │           check           │  setImmediate
│  ├───────────────────────────┤
└──┤      close callbacks      │  socket.on('close', ...)
   └───────────────────────────┘
```

### 3. What's the difference between microtasks and macrotasks?

- **Microtasks:** `Promise.then`, `queueMicrotask`, `process.nextTick` (Node — runs before other microtasks, even before other Promise callbacks)
- **Macrotasks:** `setTimeout`, `setInterval`, `setImmediate`, I/O callbacks

The **microtask queue drains completely** after each macrotask finishes, before the next macrotask runs.

```js
console.log("1 - sync");
setTimeout(() => console.log("2 - macrotask"), 0);
Promise.resolve().then(() => console.log("3 - microtask"));
process.nextTick(() => console.log("4 - nextTick"));
console.log("5 - sync");
// Output: 1, 5, 4, 3, 2
```

### 4. `setImmediate` vs `setTimeout(fn, 0)` — what's the difference?

Order is non-deterministic in the main module, but inside an I/O callback, `setImmediate` always fires before timers — because the poll phase (where I/O callbacks run) is followed by the check phase (`setImmediate`), and only then loops back to timers.

### 5. Why doesn't Node block on I/O operations?

libuv delegates I/O to an OS-level **thread pool** (default 4 threads, configurable via `UV_THREADPOOL_SIZE`). This frees the main thread to keep processing the event loop while I/O happens in the background.

### 6. What can block the Node event loop, and how do you avoid it?

CPU-heavy synchronous code — large loops, `JSON.parse` on huge payloads, synchronous crypto/hashing, `fs.readFileSync`. Mitigate with **worker threads**, **clustering**, or offloading work to a queue/separate service.

### 7. Explain what happens when you call `fs.readFile`.

It's non-blocking — Node delegates the read to the libuv thread pool, returns control immediately, and queues the callback once the read completes. The event loop picks it up in the **poll** phase and executes it on the main thread.

---

## Callbacks

### 30. What is "callback hell" and how is it solved?

The old-school async pattern is `fn(args, (err, result) => {...})` — Node core APIs follow the **error-first callback** convention. Nesting many of these creates deeply indented, hard-to-follow code ("callback hell"), which is why Promises and later `async/await` were introduced.

### 31. How do you convert a callback-style function into a Promise-based one?

```js
const { promisify } = require("util");
const readFileAsync = promisify(fs.readFile);
```

`util.promisify` wraps a Node-style callback function (last arg `(err, result) => {}`) into one that returns a Promise.

---

## Error Handling

### 46. How do you create and handle custom errors?

```js
class ValidationError extends Error {
  constructor(message) {
    super(message);
    this.name = "ValidationError";
    Error.captureStackTrace?.(this, ValidationError);
  }
}

try {
  throw new ValidationError("bad input");
} catch (err) {
  if (err instanceof ValidationError) {
    /* handle */
  }
} finally {
  // always runs
}
```

### 47. What's the difference between operational and programmer errors (Node convention)?

**Operational errors** are expected failure modes — bad input, network down, DB timeout — and should be handled gracefully. **Programmer errors** are bugs — calling a method on `undefined`, typos — and the convention is to let the process crash and fix the underlying code rather than paper over it.

### 48. Should you rely on `process.on('uncaughtException')`?

Only as a last-resort safety net, never as a substitute for proper error handling. After an uncaught exception the process is in an undefined state — best practice is to log the error and exit gracefully (e.g. let a process manager restart it), not to keep running.

### 49. Are errors thrown in async Express route handlers caught automatically?

Pre-Express 5, no — you need `try/catch` and call `next(err)` yourself, or wrap handlers in a helper that does this for you. Express 5 catches rejected promises from async handlers automatically.

---

## Node.js Specifics

### 50. What are streams, and why use them?

Streams let you process large amounts of data (files, network) **without loading it all into memory at once**.

```js
const readStream = fs.createReadStream("big.txt");
const writeStream = fs.createWriteStream("out.txt");
readStream.pipe(writeStream);
```

**Types:** Readable, Writable, Duplex (both), Transform (modifies data as it passes through).

### 51. What is backpressure in streams?

When a writable stream can't keep up with incoming data, `write()` returns `false`, signaling the producer to pause and wait for the `'drain'` event before writing more. `.pipe()` handles this automatically.

### 52. What are Buffers?

Raw binary data handling in Node (`Buffer.from`, `Buffer.alloc`) — allocated outside the V8 heap, used for things like file/network I/O.

### 53. When would you use `child_process`, `cluster`, or `worker_threads`?

| API                             | Use case                                                                                           |
| ------------------------------- | -------------------------------------------------------------------------------------------------- |
| `child_process.spawn/exec/fork` | run external commands or separate Node processes                                                   |
| `cluster`                       | fork multiple processes sharing one port (1 per CPU core) — scales across cores                    |
| `worker_threads`                | true multithreading within one process, shares memory via `SharedArrayBuffer` — for CPU-bound work |

### 54. What are the key `package.json` fields you should understand?

`main`/`exports` (entry points), `scripts`, `dependencies` vs `devDependencies` vs `peerDependencies`, semver ranges (`^` = compatible minor, `~` = compatible patch), `engines` (required Node version).

### 55. How does Node handle environment/config?

Via `process.env` (often loaded from `.env` files using `dotenv`) and `process.argv` for CLI arguments.

### 56. How does `EventEmitter` work?

```js
const EventEmitter = require("events");
class MyEmitter extends EventEmitter {}
const emitter = new MyEmitter();
emitter.on("event", (data) => console.log(data));
emitter.emit("event", { x: 1 });
```

It's the core pub/sub pattern underlying most of Node's async APIs (streams, servers, etc.) — you register listeners with `.on()` and trigger them with `.emit()`.

---

## Memory Management & Performance

### 57. How does garbage collection work in V8?

Generational GC — objects start in the "young generation" and are promoted to "old generation" if they survive multiple collection cycles, using a mark-and-sweep algorithm. You don't control GC directly, but you can avoid patterns that leak memory.

### 58. What are common causes of memory leaks in JS/Node apps?

1. Accidental global variables (avoided with `'use strict'`)
2. Forgotten timers/intervals holding references (always `clearInterval`/`clearTimeout` when done)
3. Detached DOM nodes still referenced (browser-specific)
4. Closures unintentionally retaining large objects
5. Unbounded caches — a `Map` or array used as a cache with no eviction policy

### 59. When would you use `WeakMap`/`WeakSet` instead of `Map`/`Set`?

`WeakMap`/`WeakSet` hold **weak references** to their keys — they don't prevent garbage collection of those objects. Ideal for attaching metadata to an object's lifecycle (private data, caches keyed by object) without causing a memory leak when the object is otherwise discarded.

### 60. What should you avoid in request handlers to prevent blocking the event loop?

Synchronous, CPU-heavy operations — `fs.readFileSync`, heavy computation loops, synchronous crypto — since they block the single thread and stall every other in-flight request.

---

## System Design / Architecture (Node-flavored)

### 72. How would you scale a Node.js API horizontally?

Keep services stateless, put a load balancer in front, run multiple processes per box via `cluster` or a process manager like PM2, and externalize any session state to something shared like Redis.

### 73. How do you debug a memory leak in production?

Take heap snapshots (`--inspect` + Chrome DevTools, or tools like `clinic.js`), compare snapshots over time to see which object types are growing, and correlate with suspected code paths (uncleared timers, unbounded caches).

### 74. How do you rate-limit an API in Node?

Use middleware (e.g. `express-rate-limit`) implementing an algorithm like **token bucket** or **leaky bucket**; for a distributed/multi-instance API, back the counter with Redis so limits are shared across instances.

### 75. Monolith vs microservices — when do you reach for a message queue?

Monoliths are simpler to develop/deploy but scale and fail as one unit; microservices scale and deploy independently at the cost of operational complexity. Reach for a message queue (BullMQ, RabbitMQ, Kafka) when you need to decouple services, handle async/background work, or smooth out bursty load.

### 76. What are common caching strategies?

In-memory (`Map` or an LRU cache) for single-instance speed, Redis for shared/distributed caching, HTTP caching headers (`Cache-Control`, `ETag`) for client/CDN caching, and a clear invalidation strategy (TTL, event-based invalidation) so stale data doesn't linger.

---

## Node.js Fundamentals — Additional Concepts

### 102. What is Node.js?

Node.js is a JavaScript runtime built on top of the V8 engine that allows JavaScript to run outside the browser. It is especially strong for backend services, APIs, real-time systems, and I/O-heavy applications.

### 103. How does Node.js work under the hood?

Node.js uses V8 to execute JavaScript and libuv to handle asynchronous operations like file I/O, networking, and timers. JavaScript runs on a main thread, while libuv and the OS help Node manage concurrency efficiently.

### 104. Is Node.js single-threaded?

JavaScript execution in Node.js is single-threaded, meaning your code runs on one main thread. However, Node can still handle many concurrent operations through the event loop, the OS, and libuv's worker threads.

### 105. What is libuv?

libuv is a C library used by Node.js to provide the event loop, async I/O, and a thread pool. It is one of the key reasons Node can efficiently handle many non-blocking operations.

### 106. What is the difference between blocking and non-blocking I/O?

Blocking I/O stops the execution of other code until the operation finishes, while non-blocking I/O allows the application to continue processing other work. Node.js is designed around non-blocking I/O because it improves scalability for backend services.

### 107. Why is Node.js good for APIs and real-time apps?

Node.js is efficient for APIs and real-time apps because it handles many concurrent I/O operations well with low overhead. It is especially strong when the workload involves network requests, databases, sockets, and external services instead of heavy CPU computation.

### 108. What is the difference between `readFile` and `createReadStream`?

`readFile` loads the entire file into memory before making it available, which is fine for small files. `createReadStream` reads the file in chunks, which is better for large files because it uses less memory and supports streaming.

### 109. What is middleware in Node.js applications?

Middleware is a function that runs between receiving a request and sending a response, usually in frameworks like Express. It is commonly used for logging, authentication, validation, error handling, and request transformation.

### 110. What is the difference between `process.nextTick()` and `setTimeout(..., 0)`?

`process.nextTick()` schedules a callback to run before the event loop continues to the next phase, while `setTimeout(..., 0)` schedules it in the timers phase. Because of that, `process.nextTick()` runs sooner and has higher priority.

### 111. What is the purpose of the `path` module?

The `path` module helps work with file and directory paths in a safe, cross-platform way. It is useful for joining paths, resolving absolute paths, extracting extensions, and avoiding manual string concatenation.

### 112. What is the difference between sync and async methods in the `fs` module?

Sync methods block the event loop until the operation finishes, while async methods allow other work to continue meanwhile. In backend applications, async methods are usually preferred because they improve responsiveness and scalability.

### 113. How do you handle file uploads in Node.js?

File uploads are usually handled by receiving multipart form data, validating file type and size, storing the file locally or in cloud storage, and processing it safely. For large files, streams are preferred to avoid loading everything into memory.

### 114. What is connection pooling?

Connection pooling is the practice of reusing database connections instead of creating a new one for every request. It improves performance, reduces overhead, and helps the application scale more efficiently.

### 115. How do you improve Node.js application performance?

Common ways include avoiding blocking code, using async I/O, optimizing database queries, adding caching, using streams for large data, reducing unnecessary work per request, and moving CPU-heavy tasks out of the main thread.

### 116. How do you secure a Node.js API?

You secure a Node.js API with input validation, authentication, authorization, rate limiting, secure headers, proper error handling, HTTPS, and safe secret management. Security is not one feature but a set of layers applied consistently.

### 117. What is idempotency in backend APIs?

Idempotency means that making the same request multiple times has the same effect as making it once. It is important in APIs involving payments, retries, and distributed systems because it helps prevent duplicates and inconsistent state.

### 118. What is the difference between authentication and authorization?

Authentication verifies who the user is, while authorization determines what the user is allowed to do. In practice, authentication usually happens first, and authorization checks happen after identity is known.

### 138. What is the event loop in Node.js?

The event loop is the mechanism that keeps Node running and processes asynchronous callbacks when the call stack is free. It coordinates timers, I/O callbacks, and other async tasks so Node can handle many operations without blocking.

### 139. Why is Node.js not ideal for CPU-heavy tasks?

CPU-heavy work can block the main thread and prevent the event loop from handling other requests. For this kind of workload, it is often better to use Worker Threads, child processes, queues, or another service designed for computation-heavy tasks.

### 140. What is a stream in Node.js?

A stream is a way to process data piece by piece instead of loading everything at once into memory. Streams are useful for large files, video, logs, uploads, and network communication because they improve memory efficiency.

### 141. What is a Buffer in Node.js?

A Buffer is a data structure used to handle raw binary data directly in memory. It is commonly used when working with files, streams, images, network packets, and other non-text data.

### 142. What is `EventEmitter`?

`EventEmitter` is a core Node.js pattern that allows objects to emit named events and other parts of the code to listen for them. It is useful for decoupling parts of the application and is widely used across Node internals and custom application code.

### 143. What is the difference between CommonJS and ES Modules in Node.js?

CommonJS uses `require` and `module.exports`, while ES Modules use `import` and `export`. CommonJS was the traditional module system in Node, but ES Modules are now officially supported and are the standard JavaScript module format.

### 144. How do you handle errors in Node.js?

Errors in Node.js can be handled with `try/catch` for synchronous code and `async/await`, `.catch()`, or error-first callbacks for asynchronous code. In APIs, it is also important to centralize error handling and return consistent responses.

### 145. What is backpressure in streams?

Backpressure happens when data is being produced faster than it can be consumed. Node streams help manage this automatically so memory usage does not grow uncontrollably during file processing or network transfers.

### 146. What are Worker Threads?

Worker Threads allow Node.js to run JavaScript in separate threads for CPU-intensive tasks. They are useful when heavy computation would otherwise block the main thread and slow down the whole application.

### 147. What is clustering in Node.js?

Clustering is a way to run multiple Node.js processes to take advantage of multiple CPU cores. This improves throughput and availability because each process can handle incoming requests independently.

### 148. What is the difference between `spawn`, `exec`, and `fork`?

`spawn` starts a new process and streams data, `exec` runs a command and buffers the output, and `fork` creates a new Node.js process with built-in communication between parent and child. The choice depends on the use case and output size.

### 149. What is the purpose of environment variables in Node.js?

Environment variables are used to store configuration values like ports, database URLs, API keys, and secrets outside the codebase. This makes applications more secure and easier to configure across different environments.

### 152. What's the difference between a stream in paused mode and one in flowing mode?

A **Readable** stream operates in one of two modes:

- **Paused mode** (the default) — you must explicitly call `stream.read()` to pull a chunk of data out. Nothing flows until you ask for it.
- **Flowing mode** — data is read from the underlying source automatically and pushed to you as fast as possible via `'data'` events, without you calling `read()`.

A stream switches from paused to flowing when you attach a `'data'` event listener, call `stream.resume()`, or call `stream.pipe()`. It switches back to paused if you call `stream.pause()` or remove all `'data'` listeners (and there's no `pipe()` destination consuming it).

```js
const readStream = fs.createReadStream("big.txt");

// Flowing mode — data pushed to you
readStream.on("data", (chunk) => console.log("got chunk:", chunk.length));

// Paused mode — you pull data yourself
readStream.on("readable", () => {
  let chunk;
  while ((chunk = readStream.read()) !== null) {
    console.log("pulled chunk:", chunk.length);
  }
});
```

In practice, `.pipe()` handles this switching (and backpressure — see [Q51](#51-what-is-backpressure-in-streams)) for you, which is why it's the recommended way to consume streams.

### 153. How can we create "n" number of Node threads, where "n" is the number of cores on the CPU, ensuring that all threads will run simultaneously?

Use the **`cluster`** module together with `os.cpus().length` to fork one worker **process** per CPU core. Because each forked worker is a separate OS process, the operating system schedules them onto separate cores — giving true simultaneous execution, unlike Node's default single-threaded event loop.

```js
const cluster = require("cluster");
const os = require("os");

if (cluster.isPrimary) {
  const numCPUs = os.cpus().length;
  for (let i = 0; i < numCPUs; i++) {
    cluster.fork(); // one worker process per core
  }
} else {
  // worker code — e.g. each worker runs its own HTTP server instance,
  // and cluster load-balances incoming connections across them
  require("./server");
}
```

The equivalent using true **threads** instead of processes is the `worker_threads` module — useful when you want to share memory (via `SharedArrayBuffer`) rather than run fully isolated processes:

```js
const { Worker } = require("worker_threads");
const os = require("os");

for (let i = 0; i < os.cpus().length; i++) {
  new Worker("./worker.js");
}
```

Either way, the key idea is the same: read `os.cpus().length` to size the pool to the machine's actual core count, then spin up that many independent execution contexts (processes or threads) so the OS can run them in parallel instead of interleaving them on one thread.

---

## Multi-Threading in Node.js

### 154. Is Node.js single-threaded or multi-threaded?

Both, depending on what you mean. **Your JavaScript code** runs on a single main thread — one call stack, executing one statement at a time. But **the Node.js platform** is not single-threaded under the hood: libuv maintains a background **thread pool** (default 4 threads) for things like file I/O and DNS lookups, and you can explicitly add more threads/processes yourself via `worker_threads` or `cluster`.

So "Node is single-threaded" is really shorthand for "your JS logic runs on one thread by default" — it doesn't mean the runtime as a whole uses only one OS thread.

### 155. What is the libuv thread pool, and how is it different from `worker_threads`?

The **libuv thread pool** is internal and automatic — Node uses it behind the scenes for a fixed set of operations (`fs` async methods, DNS lookups via `dns.lookup`, some `crypto` functions like `pbkdf2`) that don't have native async OS APIs. You don't control what runs on it directly, only its size (`UV_THREADPOOL_SIZE`).

`worker_threads` is a **user-facing API** — you explicitly spin up a JS execution context on a separate thread to run _your own_ code (e.g. CPU-heavy computation), and you control exactly what runs there and how it communicates back.

### 156. What is the `worker_threads` module, and when should you use it?

`worker_threads` lets you run JavaScript in a separate thread within the same process, each with its own V8 instance and event loop. Use it for **CPU-bound work** — image processing, heavy parsing, cryptographic hashing, complex calculations — that would otherwise block the main thread's event loop and stall every in-flight request. It's not useful for I/O-bound work, since Node already handles that asynchronously without extra threads.

### 157. How do you create a worker and communicate with it?

```js
// main.js
const { Worker } = require("worker_threads");

const worker = new Worker("./worker.js", { workerData: { input: 42 } });

worker.on("message", (result) => console.log("Result from worker:", result));
worker.on("error", (err) => console.error("Worker error:", err));
worker.on("exit", (code) =>
  console.log(`Worker stopped with exit code ${code}`),
);
```

```js
// worker.js
const { parentPort, workerData } = require("worker_threads");

const result = workerData.input * 2;
parentPort.postMessage(result);
```

`workerData` passes initial input when the worker is created; `parentPort.postMessage` / `worker.on('message')` handle ongoing two-way communication after that.

### 158. When you send data to a worker, is it copied or shared?

By default, data passed via `postMessage` (or `workerData`) is **copied** using the structured clone algorithm — the worker gets an independent copy, not a reference to the original. This is safe but costs time/memory for large payloads. To actually **share** memory instead of copying it, you need a `SharedArrayBuffer` (see [Q159](#159-what-is-sharedarraybuffer-and-how-does-it-let-threads-share-memory-directly)), or you can transfer ownership of a buffer with zero copy using `postMessage(data, [transferList])`.

### 159. What is `SharedArrayBuffer`, and how does it let threads share memory directly?

A `SharedArrayBuffer` is a fixed-length raw binary buffer that multiple threads (main thread and workers) can view and mutate **simultaneously**, backed by the same underlying memory — unlike a regular `ArrayBuffer` or object, which gets copied when passed to a worker.

```js
const sab = new SharedArrayBuffer(4);
const view = new Int32Array(sab);

// pass `sab` to a worker via workerData — both sides now read/write the *same* memory
```

This avoids copy overhead for large shared datasets, but introduces classic concurrency hazards (race conditions) since multiple threads can write to it at once.

### 160. Why do you need `Atomics` when using `SharedArrayBuffer`?

Because multiple threads can read/write the same memory concurrently, ordinary reads and writes on a `SharedArrayBuffer` are subject to race conditions. `Atomics` provides operations (`Atomics.add`, `Atomics.load`, `Atomics.store`, `Atomics.wait`, `Atomics.notify`) that are guaranteed to complete as a single, uninterruptible step — safe to use across threads without an external lock.

```js
Atomics.add(view, 0, 1); // atomic increment — safe even if two threads do this at once
Atomics.load(view, 0); // safely read the current value
Atomics.wait(view, 0, 0); // block this thread until the value at index 0 changes from 0
```

### 161. `child_process` vs `cluster` vs `worker_threads` — what's the real distinction?

All three let you run code outside the main thread, but at different levels:

| API              | Unit of execution                   | Memory                                                     | Typical use case                                                       |
| ---------------- | ----------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------------------- |
| `child_process`  | separate OS process, any executable | fully isolated                                             | run external programs (ffmpeg, git), or spawn independent Node scripts |
| `cluster`        | separate OS process, Node only      | fully isolated (built on `child_process.fork`)             | scale an I/O-bound server across CPU cores, sharing a listening port   |
| `worker_threads` | thread within the same process      | isolated by default, **shareable** via `SharedArrayBuffer` | offload CPU-bound work without process overhead                        |

Rule of thumb: **`cluster`** for "run more copies of my whole server to use all cores," **`worker_threads`** for "do this one heavy computation off the main thread without blocking requests."

### 162. How does the `cluster` module distribute incoming connections across worker processes?

The primary process holds the server socket and hands off incoming connections to worker processes. On most platforms this uses a **round-robin** approach (the primary accepts the connection and dispatches it to the next worker in rotation) — the OS-level scheduling isn't relied on for load balancing; Node's cluster implementation does it explicitly (except on Windows, which uses a different strategy).

### 163. How do you detect and restart a crashed worker in a cluster?

Listen for the `'exit'` event on the primary and fork a replacement:

```js
cluster.on("exit", (worker, code, signal) => {
  console.log(`Worker ${worker.process.pid} died (code: ${code})`);
  cluster.fork(); // replace it to keep the pool at full size
});
```

This is the basis of zero-downtime resilience patterns — a crash in one worker doesn't take down the whole app, and the pool self-heals.

### 164. What are the downsides of using `worker_threads`?

- **Serialization cost** — data passed via `postMessage` is structured-cloned by default, which is slow for large payloads (mitigated by `SharedArrayBuffer` or transferable objects).
- **Startup overhead** — spinning up a worker (new V8 instance, new event loop) isn't free; don't create one per tiny task.
- **No shared closures** — a worker doesn't have access to variables/functions from the main thread's scope; only what you explicitly pass in.
- **Debugging complexity** — errors inside a worker must be explicitly forwarded (`worker.on('error', ...)`), and stack traces across threads are harder to follow.

### 165. What is a worker pool, and why avoid creating a new worker per request/task?

A **worker pool** is a fixed set of long-lived workers that pick up tasks from a queue, instead of spawning (and tearing down) a brand-new worker for every unit of work. Since creating a worker has real startup cost (new V8 instance + event loop), spawning one per incoming request under load would add latency and quickly exhaust resources.

In practice, you'd either hand-roll a small pool (an array of pre-created workers, dispatching tasks round-robin) or use a library like **Piscina**, which manages worker lifecycle, queuing, and backpressure for you.

### 166. How do you size a thread/process pool correctly — does adding more threads than CPU cores help?

Size the pool to `os.cpus().length` for CPU-bound work — that's the number of tasks the machine can genuinely execute in parallel. Adding threads beyond the core count doesn't add real parallelism for CPU-bound work; the OS just time-slices more threads onto the same cores, adding context-switching overhead without speeding anything up. (More threads _can_ help for I/O-bound work, since threads spend time waiting rather than computing — but that's a different problem, and usually one Node's async I/O already solves without extra threads.)

---

## Working with Files in Node.js

### 167. What is the `fs` module, and what API styles does it provide?

`fs` is Node's built-in module for interacting with the filesystem — reading, writing, deleting, and inspecting files and directories. It offers the same functionality in three styles:

```js
const fs = require("fs");

fs.readFile("a.txt", "utf8", (err, data) => {}); // 1. callback (error-first)
const data = fs.readFileSync("a.txt", "utf8"); // 2. synchronous, blocks the event loop

const fsp = require("fs/promises");
const data2 = await fsp.readFile("a.txt", "utf8"); // 3. Promise-based
```

In backend code, prefer the Promise-based (`fs/promises`) or callback API so file I/O doesn't block other requests — reach for the `Sync` variants only in startup scripts or CLIs where blocking briefly doesn't matter.

### 168. `readFile` vs `readFileSync` vs `createReadStream` — when do you use each?

- **`readFile`** (async, callback/promise) — loads the entire file into memory, non-blocking. Fine for small-to-medium files.
- **`readFileSync`** — same, but blocks the event loop until done. Only use where blocking is acceptable (CLI tools, one-off scripts, startup config loading).
- **`createReadStream`** — reads the file in chunks instead of all at once. Use it for large files (videos, logs, big datasets) where loading the whole thing into memory would be wasteful or impossible.

```js
fs.createReadStream("huge.log")
  .on("data", (chunk) => process(chunk))
  .on("end", () => console.log("done"));
```

### 169. How do you write to a file, and what's the difference between `writeFile` and `appendFile`?

```js
await fsp.writeFile("out.txt", "hello"); // creates the file, or overwrites it if it exists
await fsp.appendFile("out.txt", " world"); // adds to the end, creates the file if missing
```

`writeFile` **replaces** the entire file content each call; `appendFile` **adds** to whatever is already there (e.g. useful for log files you write to incrementally). For very large or streamed content, use `fs.createWriteStream` instead of buffering it all in memory first.

### 170. How do you check whether a file or directory exists?

```js
try {
  await fsp.access("config.json");
  // exists
} catch {
  // doesn't exist
}
```

The old `fs.exists()` callback API is deprecated because of a race condition (the file could be deleted between the check and the subsequent read). The idiomatic pattern is to just attempt the operation (`access`, or straight to `readFile`) and handle the `ENOENT` error if it fails, rather than checking existence beforehand.

### 171. How do you get metadata about a file — size, type, timestamps?

```js
const stats = await fsp.stat("file.txt");
stats.size; // size in bytes
stats.isFile(); // true/false
stats.isDirectory(); // true/false
stats.mtime; // last modified time
```

`fs.stat` follows symlinks; use `fs.lstat` if you want information about the symlink itself rather than the file it points to.

### 172. How do you list the contents of a directory?

```js
const names = await fsp.readdir("./src"); // ['index.js', 'utils.js', ...]
const entries = await fsp.readdir("./src", { withFileTypes: true }); // Dirent[] — lets you check .isDirectory() per entry without a separate stat call
```

For recursively walking a whole tree, Node 18.17+ supports `fs.readdir(path, { recursive: true })`; older versions typically reach for a package like `glob` or a manual recursive walk.

### 173. How do you delete a file or directory?

```js
await fsp.unlink("file.txt"); // delete a single file
await fsp.rmdir("empty-dir"); // delete an empty directory
await fsp.rm("dir", { recursive: true, force: true }); // delete a directory and everything in it
```

`fs.rm` with `{ recursive: true }` is the modern replacement for the old `rmdir(path, { recursive: true })` signature, which is deprecated.

### 174. How do you rename or move a file?

```js
await fsp.rename("old-name.txt", "new-name.txt"); // rename in place
await fsp.rename("./tmp/file.txt", "./archive/file.txt"); // "move" — same operation, different destination path
```

`rename` is also how you move a file — Node doesn't distinguish "rename" from "move" the way a GUI file manager does; it's the same underlying syscall as long as source and destination are on the same filesystem/drive. Moving across drives may require a copy-then-delete instead.

### 175. How do you copy a file, and how would you copy a very large file efficiently?

```js
await fsp.copyFile("src.txt", "dest.txt"); // simple, fine for small/medium files
```

For a very large file, avoid loading it fully into memory — pipe a read stream into a write stream instead, so data flows through in chunks:

```js
fs.createReadStream("huge.iso").pipe(fs.createWriteStream("copy.iso"));
```

### 176. What's the difference between the callback-based `fs` API and `fs/promises`?

They wrap the same underlying operations, but `fs/promises` returns Promises instead of taking an error-first callback — letting you use `async/await` and `try/catch` instead of nested callbacks:

```js
// callback style
fs.readFile("a.txt", "utf8", (err, data) => {
  if (err) throw err;
  console.log(data);
});

// promise style
try {
  const data = await fsp.readFile("a.txt", "utf8");
} catch (err) {
  console.error(err);
}
```

Before `fs/promises` existed, `util.promisify(fs.readFile)` was the common way to get the same effect (see [Q31](#31-how-do-you-convert-a-callback-style-function-into-a-promise-based-one)).

### 177. How do you watch a file or directory for changes?

```js
fs.watch("config.json", (eventType, filename) => {
  console.log(eventType, filename); // 'change' or 'rename'
});
```

`fs.watch` is event-driven and generally efficient but has known cross-platform inconsistencies (e.g. behavior differs between Linux, macOS, and Windows, and it can fire duplicate events). `fs.watchFile` polls instead of using OS-level events — more consistent but less efficient. For production-grade file watching (dev servers, build tools), most projects reach for a library like **chokidar**, which smooths over these platform differences.

### 178. What is a file descriptor, and when would you work with one directly?

A file descriptor is a low-level numeric handle the OS gives you when you open a file (`fs.open`), which you then use for subsequent reads/writes/closes on that same open file (`fs.read`, `fs.write`, `fs.close`). Most day-to-day code doesn't need this — `readFile`/`writeFile`/streams handle opening and closing for you. You'd drop to the descriptor level for things like reading/writing specific byte ranges within a file, or keeping a file open across multiple operations without reopening it each time.

### 179. What are common file-system errors, and how do you handle them?

The most common are `ENOENT` (no such file or directory), `EACCES` (permission denied), and `EEXIST` (file already exists, e.g. when using an exclusive write flag). Node surfaces these as `Error` objects with a `.code` property:

```js
try {
  await fsp.readFile("missing.txt");
} catch (err) {
  if (err.code === "ENOENT") {
    // handle "file doesn't exist" specifically
  } else {
    throw err; // don't swallow errors you didn't anticipate
  }
}
```

### 180. What are common path-handling pitfalls, and how does the `path` module help?

Hand-building paths with string concatenation (`dir + '/' + file`) breaks across operating systems — Windows uses `\` as its separator, POSIX systems use `/`. The `path` module abstracts this away:

```js
path.join("a", "b", "file.txt"); // 'a/b/file.txt' (or 'a\\b\\file.txt' on Windows)
path.resolve("file.txt"); // absolute path from the current working directory
path.extname("file.txt"); // '.txt'
path.basename("/a/b/file.txt"); // 'file.txt'
path.dirname("/a/b/file.txt"); // '/a/b'
```

Another common pitfall: relative paths (`./file.txt`) are resolved relative to the **current working directory** the process was started from, not the location of the source file. To always resolve relative to the current module's own location, use `__dirname` (CommonJS) or `import.meta.url` (ESM) combined with `path.join`.

---

## Streams

### 181. What are the four fundamental stream types in Node.js?

- **Readable** — a source you read data _from_ (`fs.createReadStream`, an incoming HTTP request on the server).
- **Writable** — a destination you write data _to_ (`fs.createWriteStream`, an outgoing HTTP response).
- **Duplex** — both readable and writable, with independent internal read/write sides (a TCP socket — you can read and write to the same connection).
- **Transform** — a duplex stream where the writable side's input is transformed into the readable side's output (`zlib.createGzip()` — you write raw data in, you read compressed data out).

### 182. What is `.pipe()`, and why is it the recommended way to consume a stream?

```js
readStream.pipe(writeStream);
```

`.pipe()` connects a readable stream's output directly to a writable stream's input, automatically handling backpressure (Q184) for you — pausing the readable when the writable's internal buffer is full, and resuming it once drained. Consuming a stream manually (listening to `'data'` events and calling `write()` yourself) requires reimplementing that same backpressure handling by hand, which is easy to get wrong.

### 183. What is `stream.pipeline()`, and why is it preferred over chaining multiple `.pipe()` calls manually?

```js
const { pipeline } = require("stream");

pipeline(
  fs.createReadStream("input.txt"),
  zlib.createGzip(),
  fs.createWriteStream("input.txt.gz"),
  (err) => {
    if (err) console.error("Pipeline failed:", err);
    else console.log("Pipeline succeeded");
  },
);
```

Chaining `.pipe()` calls (`a.pipe(b).pipe(c)`) does **not** forward errors between streams — if `b` emits an error, `a` and `c` are not automatically destroyed/cleaned up, which can leak file descriptors or leave a hung process. `pipeline()` wires up multiple streams together **and** ensures that if any stream in the chain errors or closes, all the others are properly destroyed and a single callback (or a rejected promise, via `stream/promises`) reports the outcome — the recommended way to connect more than one stream since Node 10.

### 184. Walk through backpressure in detail — what actually happens at the `write()` call level?

Every writable stream has an internal buffer with a configurable size threshold (`highWaterMark`, Q188). Calling `writable.write(chunk)` returns `true` if the chunk was buffered successfully and it's safe to keep writing immediately, or `false` if the internal buffer has now exceeded `highWaterMark` — signaling the producer to **stop** writing and wait for the writable to emit a `'drain'` event before writing more.

```js
function writeData(readable, writable) {
  const chunk = readable.read();
  if (chunk === null) return;
  const canContinue = writable.write(chunk);
  if (canContinue) {
    writeData(readable, writable); // buffer has room, keep going immediately
  } else {
    writable.once("drain", () => writeData(readable, writable)); // wait for room
  }
}
```

Ignoring the `false` return value and continuing to write anyway defeats backpressure entirely — the internal buffer grows unbounded, which is exactly the memory problem streams exist to avoid. `.pipe()`/`pipeline()` handle this dance for you automatically (Q182), which is why they're recommended over manual `write()` loops.

### 185. Paused mode vs flowing mode — what actually triggers the switch between them?

A **Readable** stream starts in **paused mode** — data doesn't move until you explicitly call `stream.read()`. It switches to **flowing mode** (data pushed to you automatically via `'data'` events) when you attach a `'data'` listener, call `stream.resume()`, or call `stream.pipe()`. It switches back to paused if you call `stream.pause()`, or if `.pipe()` is the only flowing trigger and its destination stops accepting data (backpressure, Q184).

```js
// Flowing mode
readStream.on("data", (chunk) => console.log("pushed to me:", chunk.length));

// Paused mode — pull explicitly
readStream.on("readable", () => {
  let chunk;
  while ((chunk = readStream.read()) !== null) {
    console.log("I pulled:", chunk.length);
  }
});
```

Mixing both styles on the same stream (attaching a `'data'` listener and also manually calling `.read()`) leads to confusing, hard-to-predict behavior — pick one consumption style per stream.

### 186. How do you implement a custom Readable stream?

Extend `stream.Readable` and implement `_read()`, pushing data via `this.push()` until there's nothing left, then push `null` to signal the end.

```js
const { Readable } = require("stream");

class CounterStream extends Readable {
  constructor(max) {
    super();
    this.current = 1;
    this.max = max;
  }
  _read() {
    if (this.current > this.max) {
      this.push(null); // signals end-of-stream
    } else {
      this.push(String(this.current++));
    }
  }
}

new CounterStream(3).pipe(process.stdout); // prints "123"
```

`_read()` is called by the internal stream machinery whenever it needs more data — you don't call it yourself.

### 187. How do you implement a custom Writable stream?

Extend `stream.Writable` and implement `_write(chunk, encoding, callback)`, calling `callback()` once the chunk has been handled (or `callback(err)` on failure).

```js
const { Writable } = require("stream");

class LoggerStream extends Writable {
  _write(chunk, encoding, callback) {
    console.log("received:", chunk.toString());
    callback(); // signals this chunk is done — safe to send the next one
  }
}

process.stdin.pipe(new LoggerStream());
```

Forgetting to call `callback()` stalls the entire stream — nothing downstream advances because the writable never signals it's ready for the next chunk.

### 188. What is `highWaterMark`, and how does it affect stream behavior?

The size (in bytes, or number of objects in object mode) at which a stream's internal buffer is considered "full" — this is the threshold that determines when `write()` returns `false` (Q184) or when a readable stream stops buffering ahead of what's been consumed. It defaults to 16 KB for byte streams (16 for object-mode streams). Raising it lets a stream buffer more before applying backpressure — trading memory usage for fewer pause/resume cycles; lowering it applies backpressure sooner, using less memory at the cost of more overhead switching between reading and waiting.

```js
fs.createReadStream("big.txt", { highWaterMark: 64 * 1024 }); // 64 KB chunks instead of the 16 KB default
```

### 189. How do you implement a custom Transform stream, and how does it differ from a Duplex stream?

Extend `stream.Transform` and implement `_transform(chunk, encoding, callback)`, calling `this.push()` to emit output derived from the input chunk, then `callback()` when done.

```js
const { Transform } = require("stream");

class UppercaseTransform extends Transform {
  _transform(chunk, encoding, callback) {
    this.push(chunk.toString().toUpperCase());
    callback();
  }
}

process.stdin.pipe(new UppercaseTransform()).pipe(process.stdout);
```

A **Duplex** stream's readable and writable sides are independent — what you read out has no defined relationship to what was written in (like a TCP socket, where incoming and outgoing data are unrelated). A **Transform** stream is a specialized Duplex where the readable side's output is explicitly derived from the writable side's input — every Transform is a Duplex, but not every Duplex is a Transform.

### 190. What is object mode in streams?

By default, streams operate on `Buffer`/`string` chunks. Creating a stream with `{ objectMode: true }` lets it push/consume arbitrary JavaScript values (objects, numbers, arrays) instead of just binary/text data — useful for building processing pipelines over structured data (e.g. a Transform stream that receives parsed JSON objects and emits validated/enriched objects) rather than raw bytes.

```js
const { Transform } = require("stream");

const doubleNumbers = new Transform({
  objectMode: true,
  transform(num, encoding, callback) {
    this.push(num * 2);
    callback();
  },
});
```

In object mode, `highWaterMark` (Q188) counts **number of objects** buffered, not bytes.

### 191. Why does chaining `.pipe()` calls handle errors poorly, and how does this bite you in practice?

```js
// BAD — if gzip errors mid-stream, source and destination aren't cleaned up
fs.createReadStream("input.txt")
  .pipe(zlib.createGzip())
  .pipe(fs.createWriteStream("input.txt.gz"));
```

Each `.pipe()` call only forwards **data**, not **errors** — an error on the gzip transform doesn't propagate to the read or write streams, so they're left open (leaking file descriptors) and you have no single place to catch the failure. You'd need to attach an `.on('error', ...)` handler to **every** stream in the chain individually and manually call `.destroy()` on the others when one fails. `pipeline()` (Q183) does exactly this bookkeeping for you.

### 192. How do async iterators work with streams (`for await...of`)?

Since Node 10+, a Readable stream is an async iterable — you can consume it with a `for await...of` loop instead of manually attaching `'data'`/`'end'` listeners, and backpressure is still respected (the loop naturally pulls one chunk at a time).

```js
async function processFile(path) {
  const stream = fs.createReadStream(path, { encoding: "utf8" });
  for await (const chunk of stream) {
    console.log("chunk:", chunk.length);
  }
  console.log("done");
}
```

Errors thrown inside the loop body, or emitted by the stream, surface as a normal thrown exception — so a surrounding `try/catch` handles both, instead of needing a separate `'error'` event listener.

### 193. How do you collect an entire stream's data into a single value using promises?

Node's `stream/promises` module (or `stream/consumers`) provides promise-based helpers so you don't have to manually buffer chunks yourself.

```js
const { text, json, buffer } = require("stream/consumers");

const readStream = fs.createReadStream("data.json", { encoding: "utf8" });
const parsed = await json(readStream); // reads the whole stream, parses as JSON
```

Before these existed, the manual pattern was collecting chunks into an array and concatenating them in the `'end'` handler, wrapped in a `new Promise((resolve, reject) => ...)` — the built-in consumers do this same bookkeeping for you.

### 194. What are common real-world use cases for streams?

Reading/writing large files without loading them fully into memory; proxying/transforming an HTTP response body as it arrives (e.g. gzip compression middleware); processing large CSV/log files line by line; video/audio streaming to a client; and any ETL-style pipeline where data is read from one source, transformed, and written to a destination, all without materializing the entire dataset in memory at once.

### 195. What's the relationship between Node.js streams and the Web Streams API (WHATWG streams)?

The Web Streams API (`ReadableStream`, `WritableStream`, `TransformStream`) is the browser-standard streaming interface, and modern Node versions support it natively (globally available, and `stream.Readable.toWeb()`/`Readable.fromWeb()` convert between the two). They solve the same core problem but have different APIs and conventions — Node's own `stream` module predates the web standard and remains the primary interface for Node-specific APIs (`fs`, `http`, etc.), while the Web Streams API matters for code meant to be portable between Node, browsers, and other JS runtimes (Deno, Bun) that also implement it.

### 196. What are common stream-related bugs/pitfalls?

- **Forgetting an `'error'` listener** — an unhandled `'error'` event on a stream throws and can crash the process; always attach one (or use `pipeline()`, which surfaces errors through its callback instead).
- **Ignoring `write()`'s backpressure signal** — continuing to write after a `false` return grows the internal buffer unbounded, defeating the entire point of streaming (Q184).
- **Leaving a stream half-consumed** — starting to read a stream and abandoning it partway (without calling `.destroy()`) can leak the underlying file descriptor/socket.
- **Chaining `.pipe()` without cleanup** — as covered in Q191, errors don't propagate across a `.pipe()` chain, so a mid-chain failure can leave other streams open.

### 197. How do you manually create a Readable stream from an existing array or iterable, without subclassing?

`stream.Readable.from()` wraps any iterable (an array, a generator, an async generator) into a Readable stream directly, without needing to extend `Readable` and implement `_read()` yourself.

```js
const { Readable } = require("stream");

const readable = Readable.from(["a", "b", "c"]);
readable.pipe(process.stdout);

// also works with an async generator, streaming values as they're produced
async function* generate() {
  yield "x";
  yield "y";
}
Readable.from(generate()).pipe(process.stdout);
```

### 198. How would you process a huge CSV file line by line without loading the whole file into memory?

Combine a read stream with the built-in `readline` module (or a CSV-parsing Transform stream), consuming it via async iteration so each line is handled and released before the next is read.

```js
const readline = require("readline");
const fs = require("fs");

async function processCsv(path) {
  const rl = readline.createInterface({
    input: fs.createReadStream(path),
    crlfDelay: Infinity,
  });
  for await (const line of rl) {
    processLine(line); // one line in memory at a time, not the whole file
  }
}
```

---

## Must-Know Questions Checklist

### 1. Explain the event loop and microtask/macrotask ordering with an example

### 2. How does Node handle non-blocking I/O internally (libuv, thread pool)?

### 3. Streams and backpressure

### 4. `WeakMap` use case

### 5. Common memory leak patterns in Node apps

### 6. How would you scale this API to handle 10x traffic?

### 7. `worker_threads` vs `cluster` vs `child_process` — when to use each, and how do you size a pool to CPU cores?

### 8. Paused vs flowing stream modes, and how switching between them relates to backpressure

### 9. Sync vs async `fs` methods — why avoid the `*Sync` variants in request handlers, and callback vs `fs/promises`

### 10. Common file-system errors (`ENOENT`, `EACCES`) and path-handling pitfalls (`path.join` vs string concatenation, `__dirname`)

### 11. Why does chaining `.pipe()` calls handle errors poorly, and how do `pipeline()` and `for await...of` fix that? Implement a custom Transform stream from memory
