# System Design — Interview Q&A

> Every concept a recruiter/technical interviewer can ask about system design, for a Senior Full-Stack role. Each question should be answerable out loud in under 2 minutes, with a diagram or example if it helps. This is about architecture and trade-offs, not language syntax — pair it with `javascript.md`/`nodejs.md`/`python.md` for implementation-level questions.

---

## Index

- [Github repositories](#github-repositories)
- [Fundamentals & Scalability](#fundamentals--scalability) (Q1–8)
- [Load Balancing](#load-balancing) (Q9–15)
- [Caching](#caching) (Q16–24)
- [Databases — SQL vs NoSQL](#databases--sql-vs-nosql) (Q25–33)
- [Database Scaling — Replication & Sharding](#database-scaling--replication--sharding) (Q34–43)
- [CAP Theorem & Consistency Models](#cap-theorem--consistency-models) (Q44–50)
- [Message Queues & Event-Driven Architecture](#message-queues--event-driven-architecture) (Q51–58)
- [Microservices vs Monolith](#microservices-vs-monolith) (Q59–66)
- [API Design](#api-design) (Q67–73)
- [Rate Limiting & Reliability Patterns](#rate-limiting--reliability-patterns) (Q74–80)
- [Consistent Hashing & Distributed Systems Concepts](#consistent-hashing--distributed-systems-concepts) (Q81–87)
- [Security & Scalability Extras](#security--scalability-extras) (Q88–92)
- [Common "Design X" Interview Questions](#common-design-x-interview-questions) (Q93–100)
- [Back-of-the-Envelope Estimation](#back-of-the-envelope-estimation) (Q101–103)
- [Must-Know Questions Checklist](#must-know-questions-checklist)

---

## Github repositories

### System Design

- https://github.com/donnemartin/system-design-primer
- https://github.com/checkcheckzz/system-design-interview
- https://github.com/ashishps1/awesome-system-design-resources

---

### Links

- [GeeksForGeeks - System Design](https://www.geeksforgeeks.org/system-design/system-design-tutorial/)
- [GeeksForGeeks - Microservices Design Patterns](https://www.geeksforgeeks.org/system-design/microservices-design-patterns/)
- https://bytebytego.com/courses/system-design-interview/scale-from-zero-to-millions-of-users

---

## Fundamentals & Scalability

### 1. What's the difference between vertical and horizontal scaling?

**Vertical scaling** (scaling up) means adding more resources (CPU, RAM) to a single machine — simple, no architectural changes needed, but has a hard ceiling (a single machine's max specs) and a single point of failure. **Horizontal scaling** (scaling out) means adding more machines and distributing load across them — effectively unlimited ceiling and better fault tolerance, but requires the application to be designed for distribution (statelessness, data partitioning, coordination).

### 2. What's the difference between throughput and latency?

**Latency** is how long a single request takes (e.g. 50ms). **Throughput** is how many requests the system can handle per unit time (e.g. 10,000 requests/second). They're related but distinct: you can improve throughput by adding more parallel workers without changing per-request latency at all, and a system can have low latency but low throughput (fast for one user, falls over under load) or vice versa.

### 3. What's the difference between availability and reliability?

**Availability** is the percentage of time a system is operational and able to respond (e.g. "99.9% uptime"). **Reliability** is the probability a system performs correctly over a given period without failing. A system can be highly available but unreliable (always responds, but sometimes with wrong/corrupted data) or reliable but not highly available (correct when it works, but has scheduled downtime).

### 4. What do SLA, SLO, and SLI mean?

**SLI** (Service Level Indicator) is a measured metric (e.g. "99.95% of requests succeeded last month"). **SLO** (Service Level Objective) is the internal target for that metric (e.g. "99.9% success rate"). **SLA** (Service Level Agreement) is the external, often contractual, commitment to customers — usually a looser bound than the internal SLO, so there's margin before a missed SLO becomes a breached SLA.

### 5. Why does system design interviewing emphasize "trade-offs" so much?

Because almost no decision in distributed systems is free — every choice (consistency vs availability, normalization vs read speed, cache freshness vs cache hit rate) trades one desirable property for another. An interviewer is evaluating whether you can articulate _why_ you chose an approach and what you gave up, not whether you memorized "the right answer" — there usually isn't one without more context (read/write ratio, consistency requirements, budget, team size).

### 6. What is a single point of failure (SPOF), and how do you eliminate one?

A SPOF is any component whose failure takes down the entire system — a single database instance, a single load balancer, a single server with no backup. Eliminate it through **redundancy**: multiple instances behind a load balancer, database replicas with automatic failover, multi-AZ/multi-region deployment — the general principle is "no single machine's death should be able to cause an outage."

### 7. What's the difference between a stateless and a stateful service, and why does it matter for scaling?

A **stateless** service keeps no client-specific data between requests — any instance can handle any request, which makes horizontal scaling trivial (just add more identical instances behind a load balancer). A **stateful** service holds session/context tied to a specific instance (e.g. an in-memory user session), which complicates scaling — you need sticky sessions, or you need to externalize that state (to Redis, a database) so any instance can serve any request, effectively making the service itself stateless again.

### 8. What is N-tier architecture?

Splitting an application into layers with distinct responsibilities — commonly **presentation** (UI/client), **application/business logic** (API servers), and **data** (database) — each of which can be scaled, deployed, and secured independently. This is the traditional structure most web systems are still built on, even inside a "microservices" architecture (each service is often itself a small N-tier system).

---

## Load Balancing

### 9. What is a load balancer, and why do you need one?

A component that sits in front of multiple backend servers and distributes incoming requests across them — needed once a single server can no longer handle the traffic alone, or when you need redundancy (if one server dies, the load balancer stops routing to it).

### 10. What are common load-balancing algorithms?

- **Round robin** — cycles through servers in order; simple, assumes all servers/requests are roughly equal.
- **Least connections** — routes to the server with the fewest active connections; better when request costs vary.
- **IP hash** — routes based on a hash of the client's IP, giving the same client the same server consistently (a simple form of session affinity).
- **Weighted variants** of the above — give more powerful servers a proportionally larger share of traffic.

### 11. What's the difference between Layer 4 and Layer 7 load balancing?

**Layer 4** (transport layer) load balancers route based on IP address and port only, without inspecting the actual request content — fast, protocol-agnostic, but can't make routing decisions based on URL path, headers, or cookies. **Layer 7** (application layer) load balancers understand HTTP — they can route `/api/*` to one service and `/static/*` to another, inspect headers/cookies for session affinity, and terminate TLS — more flexible, at the cost of more processing overhead per request.

### 12. What are health checks, and how do load balancers use them?

Periodic requests (e.g. `GET /health`) a load balancer sends to each backend server to verify it's still responsive and healthy. If a server fails enough consecutive health checks, the load balancer stops routing traffic to it until it recovers — this is how a load balancer avoids sending users to a crashed or overloaded instance.

### 13. What is a "sticky session," and what problem does it solve (and cause)?

A load balancer configuration that routes a given client's requests to the **same** backend server every time (often via a cookie) — needed if the server holds session state in local memory. It solves the "which server has this user's session" problem cheaply, but at the cost of uneven load distribution and a harder failover story (if that specific server dies, that user's in-memory session is gone). The more scalable fix is to externalize session state (Redis) and avoid needing stickiness at all.

### 14. What is DNS-based load balancing, and how does it differ from a dedicated load balancer?

DNS load balancing returns multiple/different IP addresses for the same domain name (round-robin DNS) or routes based on geography (GeoDNS) — it operates "in front of" your infrastructure, at the domain-resolution level, often used for routing traffic to the nearest data center/region. A dedicated load balancer operates after DNS resolution, distributing traffic among servers within one location/cluster. Large systems typically use both: DNS to pick a region, then a load balancer within that region to pick a server.

### 15. What's the difference between active-active and active-passive load balancer/server setups?

**Active-active**: multiple instances all actively serve traffic simultaneously, and load is distributed across all of them — better resource utilization, higher combined throughput. **Active-passive**: one instance serves traffic while a standby (passive) instance sits idle, ready to take over if the active one fails — simpler to reason about (no concurrent-write conflicts), but wastes the passive instance's capacity during normal operation.

---

## Caching

### 16. Why is caching one of the highest-leverage tools in system design?

Reading from memory (or a fast in-memory store like Redis) is orders of magnitude faster than reading from disk or recomputing an expensive result, and most systems have highly skewed access patterns (a small fraction of data accounts for most reads) — caching that hot subset dramatically cuts latency and database load with comparatively little engineering effort.

### 17. What is cache-aside (lazy loading), and what's its main risk?

The application checks the cache first; on a miss, it reads from the database, then writes the result into the cache for next time. It's simple and only caches data that's actually requested, but has a **stale-read risk** — if the underlying data changes, the cache isn't automatically updated (you need to explicitly invalidate/update the cache key on writes) — and a "thundering herd" risk on a cold cache (see Q23).

```
read: check cache -> miss -> read DB -> write to cache -> return
write: write DB -> invalidate (or update) the cache key
```

### 18. What is write-through caching?

Every write goes to the cache **and** the database synchronously, as a single operation — reads are always guaranteed fresh from the cache, at the cost of added write latency (every write waits on both stores).

### 19. What is write-back (write-behind) caching?

Writes go to the cache immediately and are asynchronously flushed to the database later (batched) — very fast writes, but risks data loss if the cache crashes before the flush happens, and adds complexity (you need a reliable flush mechanism).

### 20. What is write-around caching?

Writes go directly to the database, bypassing the cache entirely; the cache is only populated on a subsequent **read** (cache-aside style). Good for data that's written often but read rarely, since it avoids filling the cache with data that may never be read again.

### 21. What are the common cache eviction policies?

- **LRU (Least Recently Used)** — evicts the item that hasn't been accessed in the longest time; the most common default, works well for typical access patterns.
- **LFU (Least Frequently Used)** — evicts the item accessed the fewest times; better when popularity is more stable than recency.
- **FIFO** — evicts the oldest inserted item regardless of access pattern; simplest, rarely optimal.
- **TTL-based expiration** — items expire after a fixed time regardless of usage, often combined with one of the above.

### 22. How do you keep a cache consistent with its underlying data source?

**Invalidate** the cache key on write (delete it, forcing the next read to repopulate it from the DB) — simpler and safer than trying to update the cached value in place, since invalidation can't leave stale-but-plausible data behind. For data that changes very frequently, a short TTL as a safety net limits how stale a cache entry can ever get even if an invalidation is missed.

### 23. What is cache stampede (thundering herd), and how do you prevent it?

When a popular cache key expires (or the cache restarts cold), many concurrent requests all miss the cache simultaneously and hammer the database at once trying to recompute/refetch the same value. Prevented with: a **lock/mutex** so only one request recomputes the value while others wait for it, **request coalescing**, staggered/jittered TTLs (so popular keys don't all expire at the same instant), or serving a slightly stale value while one request refreshes it in the background.

### 24. What's the difference between a local (in-process) cache and a distributed cache?

A **local cache** (e.g. an in-memory `Map` inside one server process) is extremely fast (no network hop) but only visible to that one instance — with multiple instances behind a load balancer, each has its own copy, which can be inconsistent and wastes memory duplicating the same data. A **distributed cache** (Redis, Memcached) is shared across all instances — one consistent view, but adds network latency and a new dependency that itself needs to be highly available.

---

## Databases — SQL vs NoSQL

### 25. What's the fundamental difference between SQL (relational) and NoSQL databases?

**SQL/relational** databases store data in structured tables with a fixed schema and relationships enforced via foreign keys, queried with SQL, and typically favor strong consistency (ACID transactions). **NoSQL** databases relax one or more of these — flexible/schema-less structure, horizontal scaling as a first-class design goal, and often weaker consistency guarantees in exchange for availability/partition tolerance (see CAP theorem, Q44).

### 26. What does ACID mean?

**Atomicity** — a transaction either fully completes or fully rolls back, no partial effects. **Consistency** — a transaction moves the database from one valid state to another, respecting constraints. **Isolation** — concurrent transactions don't see each other's uncommitted intermediate state. **Durability** — once committed, data survives a crash. Traditional relational databases are built around guaranteeing all four for every transaction.

### 27. When would you choose a NoSQL database over a relational one?

When you need horizontal scalability beyond what a single relational database can practically offer, when your data doesn't fit a rigid tabular schema well (deeply nested/variable documents), when write throughput matters more than complex multi-table joins/transactions, or when eventual consistency is acceptable for the use case (e.g. a social media like-count, vs. a bank balance where you'd want strong consistency).

### 28. What are the main categories of NoSQL databases?

- **Key-value stores** (Redis, DynamoDB) — simplest model, O(1) lookup by key; great for caching, sessions.
- **Document stores** (MongoDB) — store semi-structured JSON-like documents; good for nested, variable-shape data.
- **Column-family stores** (Cassandra, HBase) — optimized for writing and querying by column across huge row counts; good for time-series/analytics workloads.
- **Graph databases** (Neo4j) — optimized for traversing relationships (friend-of-a-friend, recommendation graphs).

### 29. What's the difference between normalization and denormalization, and when do you pick each?

**Normalization** splits data into separate related tables to eliminate redundancy (a user's address lives in one place, referenced by foreign key) — saves storage, keeps data consistent on update, but requires joins to reassemble a full view. **Denormalization** duplicates data across records to avoid joins (embedding the address directly in every order record) — faster reads (no join needed), at the cost of extra storage and more complex updates (the same data now lives in multiple places that must all be kept in sync). Read-heavy systems often denormalize deliberately for performance.

### 30. What is a database index, and what's the trade-off of adding one?

An index is an auxiliary data structure (commonly a B-tree) that lets the database find rows matching a condition without scanning the entire table — turns an O(n) table scan into roughly O(log n) lookup for indexed columns. The trade-off: every index speeds up reads on that column but slows down writes (the index itself must be updated on every insert/update/delete) and consumes additional storage — so you index columns that are frequently queried/filtered/joined on, not everything.

### 31. What is a composite index, and does column order matter?

An index built across multiple columns together (e.g. `(last_name, first_name)`). Column order matters — a composite index can efficiently serve queries that filter on a **prefix** of its columns (just `last_name`, or `last_name` + `first_name`) but generally can't efficiently serve a query that filters only on the second column alone (`first_name` without `last_name`), since the index is physically sorted by the first column first.

### 32. What's the N+1 query problem, and how does it show up in a system design context?

Fetching a list of records (1 query), then separately querying related data for each record in a loop (N more queries) instead of one batched/joined query — this is covered at the ORM level in `python.md`/`nodejs.md`, but at a system-design level it matters because it silently turns "one API call" into "hundreds of database round-trips" under load, often the actual root cause behind a service that "doesn't scale."

### 33. How do you decide between one large database and splitting data across multiple databases per service?

A **single shared database** is simpler to keep consistent (one place for transactions/joins across all data) but becomes a scaling bottleneck and a coupling point — every service depends on the same schema, so one team's migration can break another's queries. **Database-per-service** (common in microservices) isolates services and lets each scale/choose its own storage technology independently, but you lose cross-service joins/transactions and need patterns like the Saga pattern (Q66) for anything spanning services.

---

## Database Scaling — Replication & Sharding

### 34. What is database replication, and what problem does it solve?

Keeping copies of the same data on multiple database servers. It solves two problems: **availability** (if the primary dies, a replica can take over) and **read scalability** (reads can be spread across replicas instead of all hitting one server).

### 35. What's the difference between master-slave (primary-replica) and master-master replication?

**Primary-replica**: one node accepts writes, and changes propagate to one or more read-only replicas — simple, no write-conflict resolution needed, but the primary is a write bottleneck and a failover event (promoting a replica) has some downtime/complexity. **Master-master**: multiple nodes each accept writes and propagate changes to each other — removes the single-write-node bottleneck, but introduces the hard problem of resolving conflicting concurrent writes to the same record.

### 36. What is replication lag, and why does it matter?

The delay between a write landing on the primary and that same write becoming visible on a replica. It matters because a client that writes data and then immediately reads it back from a lagging replica might not see their own write — a common source of confusing "my update disappeared" bugs, usually solved with read-your-writes strategies (routing that user's immediate follow-up reads to the primary, or waiting for replication to catch up).

### 37. What's the difference between vertical partitioning and horizontal partitioning (sharding)?

**Vertical partitioning** splits a table by **columns** — e.g. moving rarely-used or large columns (like a blob) into a separate table/store, so the common-case query touches less data. **Horizontal partitioning (sharding)** splits a table by **rows** — different subsets of rows (e.g. by user ID range) live on entirely different database servers, so no single server holds the whole table.

### 38. What are the common sharding strategies, and what's the trade-off of each?

- **Range-based** (shard by ID range, e.g. users 1–1M on shard A) — simple, but risks uneven load if activity clusters in one range (e.g. newest users, all on the newest/hottest shard).
- **Hash-based** (shard by `hash(key) % N`) — spreads load evenly, but makes range queries ("all users created this month") expensive since matching rows are scattered across every shard, and adding/removing a shard reshuffles nearly all the data (mitigated by consistent hashing, Q81).
- **Geographic/directory-based** (shard by region, or via a lookup table mapping key → shard) — can colocate data near its users for latency, and a directory allows flexible reassignment, at the cost of an extra lookup hop and the directory itself becoming a critical dependency.

### 39. What is the "hotspot" (celebrity/hot key) problem in sharding, and how do you mitigate it?

When one shard receives disproportionately more traffic than others — e.g. a celebrity's account on a social platform gets far more reads/writes than a typical user's shard-mate — that one shard becomes a bottleneck even though the overall system has capacity. Mitigations: split especially hot keys further (sub-sharding just that key), add a caching layer in front of the hot shard, or replicate that specific hot data more aggressively than the rest.

### 40. Why is resharding (changing the number of shards) hard, and how does consistent hashing help?

With naive `hash(key) % N` sharding, changing `N` (adding/removing a shard) changes the shard almost every key maps to, requiring a massive data reshuffle. **Consistent hashing** (Q81) maps both keys and shards onto a hash ring so that adding/removing a shard only remaps the keys immediately adjacent to that shard, not the whole dataset — dramatically reducing the data movement needed to scale the cluster.

### 41. What is database federation, and how does it differ from sharding?

Federation splits a database by **function/domain** — e.g. a `users` database, a separate `orders` database, a separate `products` database — rather than splitting one giant table's rows across servers like sharding does. It's a more coarse-grained, service-oriented way to reduce load on any single database, often used alongside (not instead of) sharding within any one of those functional databases.

### 42. What is a read replica, and what's a common architecture pattern using one?

A read replica is a copy of the primary database, kept up to date via replication, dedicated to serving **read** queries. A common pattern: route all writes (and reads that must be immediately consistent) to the primary, and route the bulk of read traffic (dashboards, listings, anything tolerant of slight staleness) to one or more read replicas — this can multiply read capacity without touching the write path at all.

### 43. What are the downsides of sharding that make teams avoid it until they truly need it?

Cross-shard queries/joins become expensive or impossible without application-level stitching, transactions spanning multiple shards lose the simple guarantees a single database gives you for free, schema migrations must be run against every shard, and operational complexity (backups, monitoring, failover) multiplies by the number of shards. Most teams scale vertically and add read replicas/caching first, and only shard once genuinely necessary.

---

## CAP Theorem & Consistency Models

### 44. What is the CAP theorem?

In the presence of a network **P**artition, a distributed system must choose between **C**onsistency (every read sees the most recent write) and **A**vailability (every request gets a non-error response) — you cannot guarantee both simultaneously during a partition. In normal operation (no partition), you can have both C and A; the theorem only forces a choice when the network actually splits.

### 45. What is PACELC, and why does it extend CAP?

CAP only describes trade-offs **during a partition**. PACELC adds: **E**lse (when there's no partition), you still trade off **L**atency vs **C**onsistency — waiting for all replicas to confirm a write (strong consistency) costs latency compared to acknowledging as soon as one node has it (eventual consistency). PACELC captures that this trade-off exists even in the common case where the network is healthy, which CAP alone doesn't address.

### 46. What's the difference between strong consistency and eventual consistency?

**Strong consistency** guarantees that once a write completes, every subsequent read (from any node) sees that write immediately — simpler to reason about, but costs latency/availability (writes may need to wait for multiple nodes to agree). **Eventual consistency** guarantees only that, given no new writes, all nodes will _eventually_ converge to the same value — reads can be faster and the system stays available during partitions, but a read shortly after a write might return stale data.

### 47. What is a quorum, and how do quorum reads/writes work?

In a system with `N` replicas, a quorum requires acknowledgment from at least `W` nodes for a write and reading from at least `R` nodes for a read. If `W + R > N`, every read is guaranteed to overlap with at least one node that has the latest write, giving strong consistency without requiring _all_ `N` nodes to respond — a tunable middle ground between full consistency (`W = N`) and low-latency eventual consistency (`W = 1`).

### 48. Name a few common consistency patterns used in real systems.

**Read-your-writes** — a user always sees their own writes immediately, even if other users see it with a delay (often done by routing that user's reads to the primary for a short window after they write). **Monotonic reads** — once you've seen a value, you never see an older one on a subsequent read (avoids data "going back in time" from the user's perspective). **Causal consistency** — writes that are causally related (a reply to a comment) are seen in the correct order by everyone, even if unrelated writes can be seen in different orders.

### 49. What is a distributed transaction, and why is it harder than a single-database transaction?

A transaction that must atomically succeed or fail across multiple independent databases/services — hard because there's no single point that can enforce ACID guarantees across systems that don't share storage or a coordinator by default; a partial failure (one database commits, another crashes before committing) can leave the overall system inconsistent unless explicitly handled.

### 50. What is two-phase commit (2PC), and what's its main weakness?

A protocol for distributed transactions: a coordinator asks all participants to **prepare** (lock resources, confirm they _can_ commit) in phase one, and only if all say yes does it tell everyone to actually **commit** in phase two (otherwise, tell everyone to abort). Its main weakness is that it's a blocking protocol — if the coordinator crashes after phase one, participants are stuck holding locks indefinitely, waiting for a decision that may never come — which is why many distributed systems prefer the Saga pattern (Q66) instead for cross-service transactions.

---

## Message Queues & Event-Driven Architecture

### 51. What problem do message queues solve?

They decouple the producer of work from the consumer that processes it — the producer publishes a message and moves on immediately, instead of waiting synchronously for the consumer to finish. This smooths out traffic spikes (the queue absorbs a burst, consumers drain it at their own pace), lets producers and consumers scale/fail independently, and lets you add new consumers of the same event stream without changing the producer.

### 52. What's the difference between a message queue and a pub/sub system?

A **queue** (e.g. SQS, RabbitMQ queues) typically delivers each message to exactly **one** consumer among a pool of competing consumers — good for distributing units of work. **Pub/sub** (e.g. Kafka topics, SNS) delivers each message to **every** subscriber independently — good for broadcasting an event to multiple unrelated systems that each need to react to it (e.g. "order placed" triggers billing, shipping, and analytics, each as a separate subscriber).

### 53. What's the difference between at-least-once, at-most-once, and exactly-once delivery?

**At-most-once** — a message might be lost but is never processed twice (fire-and-forget, no retry). **At-least-once** — a message is never lost, but might be processed more than once if an acknowledgment is lost after processing but before the queue records it (requires consumers to be **idempotent**). **Exactly-once** — the ideal, but genuinely difficult/expensive to guarantee end-to-end in a distributed system; most "exactly-once" systems actually provide at-least-once delivery plus deduplication to _simulate_ exactly-once processing.

### 54. What is a dead letter queue (DLQ)?

A separate queue where messages get routed after repeatedly failing to be processed successfully (exceeding a retry limit) — instead of blocking the main queue or being silently dropped, they're set aside for manual inspection/reprocessing, so one poison message doesn't stall the entire pipeline.

### 55. Kafka vs RabbitMQ vs SQS — how do you choose?

**Kafka** is a distributed log built for high-throughput event streaming, message replay (consumers can re-read history), and multiple independent consumer groups — favored for event sourcing/analytics pipelines. **RabbitMQ** is a traditional message broker with rich routing (exchanges, topic/fanout routing) and per-message delivery guarantees — favored for classic task-queue/work-distribution use cases. **SQS** is a fully managed cloud queue — minimal operational overhead, straightforward semantics, good default choice if you're already on AWS and don't need Kafka-scale throughput or replay.

### 56. What is event sourcing?

Instead of storing only the current state of an entity, you store the full sequence of **events** that led to that state (e.g. `AccountOpened`, `Deposited $50`, `Withdrew $20` instead of just `balance: 30`) — the current state is derived by replaying events. This gives a complete audit trail and lets you reconstruct state as of any point in time, at the cost of more complex querying (you often need to project events into a read-optimized view separately — see CQRS, Q57).

### 57. What is CQRS, and why is it often paired with event sourcing?

**Command Query Responsibility Segregation** splits the model used for writes (**commands** — validate and apply a change) from the model used for reads (**queries** — an optimized, often denormalized view for fast reads). It pairs naturally with event sourcing: events are the write-side source of truth, and one or more read-optimized "projections" are built from those events specifically to serve queries efficiently, without forcing the write model to also be read-optimized.

### 58. How does backpressure apply to message queues, and how do you handle a slow consumer?

If a consumer processes messages slower than the producer publishes them, the queue's backlog grows unboundedly unless something gives — options include scaling out consumers horizontally (more workers draining the same queue), applying backpressure upstream (slow down or reject producers once the queue passes a threshold), or shedding load deliberately (drop low-priority messages) rather than letting the queue grow without bound and risk running out of memory/storage.

---

## Microservices vs Monolith

### 59. What are the pros and cons of a monolithic architecture?

**Pros:** simpler to develop, test, and deploy initially (one codebase, one deployment unit); easy in-process function calls and transactions across "modules"; less operational overhead (one thing to monitor/scale). **Cons:** the whole application scales as one unit even if only one part is a bottleneck; a bug in one module can crash the entire application; large teams working in the same codebase can step on each other; a full redeploy is needed for any change.

### 60. What are the pros and cons of a microservices architecture?

**Pros:** each service scales, deploys, and fails independently; teams can own a service end-to-end and choose their own tech stack; a bug in one service doesn't necessarily crash others. **Cons:** massively more operational complexity (service discovery, distributed tracing, network reliability between services that used to be in-process calls); cross-service transactions/consistency become hard distributed-systems problems (see Sagas, Q66); testing and debugging a request that touches 5 services is much harder than debugging one process.

### 61. What is service discovery, and why do microservices need it?

A mechanism for services to find the current network location (IP/port) of other services they depend on, since instances in a dynamic, auto-scaled environment come and go and don't have fixed addresses. Implemented either **client-side** (the calling service queries a registry like Consul/etcd and picks an instance itself) or **server-side** (the caller just hits a stable endpoint/load balancer, which consults the registry on the caller's behalf).

### 62. What is an API gateway, and what does it typically handle?

A single entry point that sits in front of a microservices architecture, routing external requests to the appropriate internal service. Commonly handles cross-cutting concerns once, instead of duplicating them in every service: authentication, rate limiting, request routing, response aggregation (combining calls to multiple services into one client-facing response), and TLS termination.

### 63. What is a service mesh, and how does it differ from an API gateway?

A service mesh (e.g. Istio, Linkerd) manages **service-to-service** (internal, east-west) traffic — retries, timeouts, mutual TLS, load balancing, and observability between microservices — typically implemented as a sidecar proxy deployed alongside each service instance. An API gateway manages **client-to-service** (external, north-south) traffic at the edge of the system. They solve similar problems (routing, resilience, observability) but for different traffic directions, and larger systems often use both.

### 64. What is distributed tracing, and why does it matter more in microservices than in a monolith?

The practice of attaching a shared trace ID to a request as it flows through multiple services, so you can reconstruct the full path and timing of that single request across service boundaries (tools: Jaeger, Zipkin, OpenTelemetry). In a monolith, a single stack trace/log file usually shows you everything; in microservices, a slow or failed request might involve five services, and without distributed tracing you have no way to see which one was the actual bottleneck or failure point.

### 65. What is the circuit breaker pattern, and what problem does it solve?

A circuit breaker wraps a call to a potentially-failing dependency and "trips open" after too many recent failures — once open, it fails fast (returns an error immediately, or a fallback) instead of continuing to call the struggling dependency, giving it time to recover and preventing the caller from piling up slow/hanging requests. After a cooldown, it lets a trial request through (half-open) to check if the dependency has recovered before fully closing again. It solves cascading failure: without it, one slow downstream service can exhaust the caller's own thread pool/connections while waiting on it, taking down the caller too.

### 66. What is the Saga pattern, and why is it used instead of a distributed transaction (2PC) in microservices?

A saga breaks a multi-service transaction into a sequence of local transactions, each with a corresponding **compensating action** to undo it if a later step fails (e.g. `ReserveInventory` → `ChargePayment` → `ShipOrder`; if `ChargePayment` fails, run `ReleaseInventory` to compensate). It avoids 2PC's blocking-lock problem (Q50) since each step commits locally and immediately, at the cost of the system passing through visible intermediate states and needing carefully designed compensations for every step.

---

## API Design

### 67. What are the core principles of REST?

**Statelessness** (each request contains everything needed to process it — no server-side session required), **resource-based URLs** (`/users/123`, not `/getUser?id=123`), standard HTTP methods mapped to actions (`GET` read, `POST` create, `PUT`/`PATCH` update, `DELETE` remove), and using HTTP status codes meaningfully (`404` not found, `201` created, `429` rate limited).

### 68. REST vs GraphQL vs gRPC — how do you choose?

**REST** — simple, cacheable (via HTTP semantics), universally understood; but can lead to over-fetching (getting fields you don't need) or under-fetching (needing multiple round-trips for related data). **GraphQL** — clients specify exactly the fields/relations they need in one request, great for complex/nested client-driven data needs (e.g. mobile apps minimizing round-trips); costs added server-side complexity (resolver design, avoiding N+1 queries, harder HTTP-level caching). **gRPC** — binary protocol (Protocol Buffers) over HTTP/2, very low latency/overhead and strongly-typed contracts; ideal for internal service-to-service communication, less suited to public browser-facing APIs (no native browser support without a proxy).

### 69. What are common API versioning strategies?

**URL versioning** (`/v1/users`, `/v2/users`) — simple, explicit, easy to route, but can lead to URL sprawl. **Header versioning** (a custom `Accept` or custom header specifying the version) — keeps URLs clean, but less discoverable/harder to test casually. **Query parameter versioning** (`/users?version=2`) — simple but easy to omit accidentally, defaulting to unexpected behavior. Whichever you choose, the harder problem is usually the _deprecation policy_ — how long old versions stay supported — not the syntax.

### 70. Offset pagination vs cursor (keyset) pagination — what's the trade-off?

**Offset pagination** (`?page=3&limit=20`, i.e. `OFFSET 40 LIMIT 20`) is simple and lets you jump to an arbitrary page, but gets slower on large offsets (the database still has to scan/skip all preceding rows) and can show duplicate/skipped items if rows are inserted/deleted between page requests. **Cursor pagination** (`?after=<last_seen_id>`) uses a stable pointer into the sorted result set, giving consistent, fast performance regardless of how deep you page, at the cost of not being able to jump directly to an arbitrary page number.

### 71. What makes an API endpoint idempotent, and why does it matter for reliability?

An idempotent endpoint produces the same end result no matter how many times the identical request is repeated (`GET`, `PUT`, `DELETE` are supposed to be idempotent by HTTP convention; `POST` typically is not). It matters because network failures make "did that request actually go through?" ambiguous — a client that safely retries an idempotent request doesn't risk creating duplicate side effects (e.g. charging a customer twice), whereas blindly retrying a non-idempotent `POST` might.

### 72. Webhooks vs polling — what's the trade-off?

**Polling** — the client repeatedly asks "anything new?" on an interval; simple to implement on both sides, but wastes requests when nothing has changed and adds latency up to one polling interval before the client notices an update. **Webhooks** — the server proactively calls a client-provided URL when an event happens; near-instant, no wasted requests, but requires the client to expose a reachable endpoint, handle retries/at-least-once delivery, and verify the webhook's authenticity (e.g. via a signature).

### 73. What responsibilities commonly get pushed into an API gateway rather than individual services?

Authentication/token validation, rate limiting/throttling, request routing and load balancing, response caching, request/response transformation, and API composition (aggregating multiple backend calls into one client-facing response) — centralizing these avoids reimplementing the same cross-cutting logic in every service.

---

## Rate Limiting & Reliability Patterns

### 74. What is the token bucket algorithm for rate limiting?

A bucket holds up to `N` tokens, refilled at a fixed rate (e.g. 10/second); each request consumes one token, and is rejected/delayed if the bucket is empty. It naturally allows short bursts (up to the bucket's full capacity) while enforcing a steady average rate over time — one of the most commonly used rate-limiting algorithms because of this burst tolerance.

### 75. What is the leaky bucket algorithm, and how does it differ from token bucket?

Requests enter a queue (the "bucket") and are processed ("leak out") at a strictly constant rate, regardless of how bursty the incoming traffic is — this smooths traffic into a steady output rate. Unlike token bucket, it doesn't allow bursts to pass through faster than the fixed leak rate; it prioritizes a perfectly smooth output over accommodating bursts.

### 76. What's the difference between fixed window and sliding window rate limiting?

**Fixed window** counts requests in discrete time buckets (e.g. "max 100 per calendar minute") — simple, but allows a burst of up to 2x the limit right at a window boundary (100 requests at 0:59, another 100 at 1:00, 200 in under 2 seconds). **Sliding window** counts requests in a rolling window relative to _now_ (the last 60 seconds, continuously), avoiding the boundary-burst problem at the cost of slightly more state to track per client.

### 77. What is exponential backoff, and why pair it with jitter?

A retry strategy where the wait time between retries grows exponentially (1s, 2s, 4s, 8s...) instead of retrying immediately or at a fixed interval — gives a struggling/recovering service breathing room instead of a barrage of instant retries making things worse. **Jitter** (adding a small random amount to each wait) prevents the "thundering herd" problem where many clients that failed at the same moment would otherwise all retry at exactly the same synchronized instants.

### 78. What is the bulkhead pattern?

Isolating resources (thread pools, connection pools) per downstream dependency so that one failing/slow dependency can't exhaust resources needed to talk to a completely unrelated dependency — named after ship bulkheads, which stop one flooded compartment from sinking the whole ship. Without it, a slow database call and a slow third-party API call might compete for the same limited connection pool, and one going down drags the other's callers down with it.

### 79. Why do timeouts matter as much as retries in a reliable system?

A retry without a timeout can hang indefinitely waiting on a dependency that will never respond, tying up a thread/connection that could otherwise serve other requests — timeouts bound how long you'll wait before giving up and freeing that resource (to fail fast, fall back, or retry). Every network call in a reliable system needs an explicit timeout; relying on the OS/library default (which may be very long or infinite) is a common hidden cause of cascading slowdowns.

### 80. What is graceful degradation, and give an example?

Designing a system to keep functioning, in a reduced but still useful way, when a non-critical dependency fails — rather than failing the entire request. Example: an e-commerce product page whose "customers also bought" recommendations service is down can still render the core product info and let the user check out; it just omits or shows a placeholder for the recommendations widget instead of erroring the whole page.

---

## Consistent Hashing & Distributed Systems Concepts

### 81. What is consistent hashing, and what problem does it solve?

A hashing scheme that maps both data keys and server nodes onto points on a conceptual ring (via a hash function); a key belongs to the first node found going clockwise from its position on the ring. When a node is added or removed, only the keys between it and its neighbor need to move — not the entire dataset, unlike naive `hash(key) % N` sharding where changing `N` reshuffles almost everything (see Q40).

### 82. What are virtual nodes in consistent hashing, and why are they needed?

Instead of placing each physical server at one point on the hash ring, each physical server is represented by many virtual points spread around the ring. Without virtual nodes, a small number of physical servers can end up unevenly distributed on the ring by chance, causing some servers to own a disproportionate share of keys; virtual nodes average this out, giving much more even load distribution across physical servers of possibly different capacities (a bigger server just gets more virtual nodes).

### 83. What is a gossip protocol, and where is it used?

A way for nodes in a distributed system to spread state/membership information by periodically exchanging what they know with a few random peers, similar to how rumors spread through a social network — over several rounds, information propagates to the whole cluster without any single node needing to talk to everyone directly. Used for cluster membership and failure detection in systems like Cassandra and Consul, since it scales well and tolerates individual node failures without a single coordinator.

### 84. What is leader election, and why do distributed systems need it?

The process by which nodes in a cluster agree on a single node to act as the coordinator/primary for some responsibility (e.g. accepting writes, coordinating a task) — needed because many operations require a single source of truth to avoid conflicts, but you can't just hardcode "node A is always the leader" since nodes fail. Algorithms like Raft and Paxos solve this: they let a cluster agree on a leader (and re-elect one if it fails) even with unreliable networks and node crashes.

### 85. What is a heartbeat, and how is it used for failure detection?

A periodic "I'm still alive" signal a node sends to others (or to a coordinator) — if a node stops sending heartbeats for longer than a timeout threshold, it's presumed dead/unreachable and other nodes react accordingly (a load balancer stops routing to it, a leader-election process kicks in). The core tuning trade-off: a short timeout detects failures fast but risks false positives from a slow-but-alive node (e.g. a GC pause); a long timeout avoids false positives but means slower failure detection.

### 86. What is a vector clock, and what problem does it solve?

A mechanism for tracking causality between events across different nodes in a distributed system without relying on synchronized wall-clock time (which distributed systems can't perfectly guarantee) — each node keeps a counter per node it knows about, incrementing its own on each event and merging counters when nodes communicate. This lets the system determine whether one event definitely happened before another, or whether they were concurrent (and therefore potentially conflicting), which is essential for correctly resolving conflicting writes in systems with eventual consistency.

### 87. What is a distributed lock, and what's a common pitfall when implementing one?

A lock that coordinates mutually-exclusive access to a resource across multiple separate processes/machines (rather than threads within one process), often implemented using Redis (`SET key value NX PX ttl`) or Zookeeper. Common pitfall: a lock with a TTL can expire while its holder is still working (e.g. paused by a long GC), letting a second process acquire the same lock and both processes then act concurrently on the resource they each believe they hold exclusively — mitigated with fencing tokens (a monotonically increasing number handed out with each lock acquisition, checked by the protected resource itself to reject stale holders).

---

## Security & Scalability Extras

### 88. What are the common approaches to authenticating users at scale, and how do they trade off?

**Session-based** — the server stores session state (often in Redis for multi-instance access) and the client holds an opaque session ID cookie; easy to revoke (just delete the server-side session), but requires a shared session store that every instance can reach. **Token-based (JWT)** — the server issues a signed, self-contained token holding the user's claims; no server-side lookup needed to validate it (fast, stateless, scales trivially horizontally), but harder to revoke before expiry (the token is valid until it expires unless you maintain a blocklist, which reintroduces shared state).

### 89. What are common strategies for mitigating a DDoS attack?

Rate limiting at the edge (Q74–76), a CDN/reverse proxy absorbing and filtering traffic before it reaches origin servers, auto-scaling to absorb a legitimate traffic spike vs. detecting and blocking clearly malicious patterns, and specialized DDoS-protection services (e.g. Cloudflare) that can distinguish and drop attack traffic at massive scale before it ever reaches your infrastructure.

### 90. What's the difference between encryption in transit and encryption at rest?

**In transit** protects data while it moves across a network (TLS/HTTPS between client and server, or between internal services) — protects against eavesdropping/tampering on the wire. **At rest** protects data stored on disk (encrypted database volumes, encrypted backups) — protects against someone who gains access to the physical storage or a backup file without also having the decryption keys. A secure system needs both; either alone leaves a gap.

### 91. What is a secrets manager, and why not just put credentials in environment variables or config files?

A dedicated service (AWS Secrets Manager, HashiCorp Vault) for storing and controlling access to sensitive credentials (DB passwords, API keys) — it centralizes rotation (change a credential in one place instead of redeploying every service that uses it), fine-grained access control (which service/role can read which secret), and audit logging (who accessed what secret, when). Plain environment variables/config files usually end up committed to version control by accident at some point, and don't support rotation or access auditing at all.

### 92. What is the principle of least privilege, and how does it apply to system design?

Every component (user, service, credential) should have only the minimum access it actually needs to do its job — not more "just in case." Applied at the system level: a service that only reads from a database shouldn't hold write credentials; a microservice handling public image uploads shouldn't have access to the payments database at all. This limits the blast radius if any one component is compromised — the attacker only gains whatever that component itself was allowed to touch.

---

## Common "Design X" Interview Questions

### 93. What's a good general framework for answering a "design X" system design question?

1. **Clarify requirements** — functional (what must it do) and non-functional (scale, latency, consistency needs) — don't assume, ask.
2. **Estimate scale** — back-of-envelope numbers for users, QPS, storage (see Q101–103) to inform every later decision.
3. **Sketch a high-level design** — main components and how data flows between them, before diving into any one piece.
4. **Deep-dive on 1–2 interesting components** — usually wherever the interesting trade-offs live (the data model, the caching strategy, how you handle a specific hard requirement).
5. **Discuss bottlenecks and trade-offs** — what breaks first at 10x scale, and what you'd do about it.

The biggest interview mistake is jumping straight to a detailed design for one component before agreeing on requirements and scale with the interviewer.

### 94. How would you approach designing a URL shortener (like bit.ly)?

**Core need:** map a long URL to a short, unique code and redirect on lookup. **Key design decisions:** how to generate short codes (a counter converted to base62, or a hash of the URL truncated and checked for collisions), a key-value store for the mapping (read-heavy workload — cache aggressively, since redirects vastly outnumber creations), and a `301`/`302` redirect on lookup (a `302` avoids browsers caching the redirect forever, useful if you want to change the mapping or track click analytics on every hit).

### 95. How would you approach designing a rate limiter as a standalone service?

Pick an algorithm (token bucket is a common default — see Q74), store per-client counters in a fast shared store (Redis, since multiple API gateway instances need a consistent view of each client's usage), and decide on the enforcement point (at the API gateway, so individual services don't each need to reimplement it). At scale, also consider: do you need perfectly precise global limits (requiring a single source of truth, adding latency), or is an approximate per-instance limit good enough (faster, no shared-state round trip, but allows some over-limit slop across instances)?

### 96. How would you approach designing a chat application (like WhatsApp)?

**Key requirements to clarify:** one-to-one vs. group chat, delivery/read receipts, online presence, message history/search. **Core pieces:** a persistent connection per client (WebSockets, not polling, for real-time delivery) with a routing layer that knows which server holds which user's connection; a message store (often a wide-column/NoSQL store, since messages are append-heavy and queried mostly by conversation + time range); a **fan-out** strategy for group chats (write the message once per recipient's inbox at send time vs. fetching from a shared conversation log at read time — the classic write-heavy vs. read-heavy trade-off); and offline delivery (queue messages for a disconnected user, push on reconnect).

### 97. How would you approach designing a news feed (like Twitter/Instagram's home timeline)?

The central trade-off is **fan-out on write vs. fan-out on read**. **Fan-out on write**: when a user posts, immediately push that post into every follower's precomputed feed — makes reading the feed just a fast lookup, but is expensive/wasteful for users with millions of followers (a single post triggers millions of writes). **Fan-out on read**: compute a user's feed on demand by pulling recent posts from everyone they follow at request time — cheap for the poster regardless of follower count, but more expensive per feed read, especially for users following many accounts. Most real systems use a **hybrid**: fan-out on write for typical users, but fan-out on read (or a special-cased path) for "celebrity" accounts with huge follower counts, to avoid the write-amplification problem.

### 98. How would you approach designing a distributed cache (like Redis) from scratch?

**Core pieces:** an in-memory key-value store per node, a way to distribute keys across nodes (consistent hashing, Q81, so adding/removing a node doesn't reshuffle everything), replication per shard for availability (if a node holding some keys dies, a replica can serve them), and an eviction policy (Q21) for when memory fills up. Also worth discussing: how clients discover which node owns a given key (a smart client that hashes locally, vs. a proxy layer that routes for them), and whether you need persistence (snapshotting to disk) to survive a full cluster restart without losing all cached data.

### 99. How would you approach designing a notification system (push/email/SMS) that serves multiple product features?

Treat it as an event-driven pipeline: producing services publish "notify this user of X" events onto a queue/topic (decoupling the triggering feature from delivery, Q51–52) rather than calling a notification API synchronously and blocking on it. A notification service consumes these events, checks user preferences/quiet-hours/rate limits (don't spam one user with 20 notifications in a minute), picks the right channel(s), and hands off to channel-specific providers (APNs/FCM for push, an email/SMS gateway) — each with its own retry/dead-letter handling (Q54) since third-party delivery providers fail intermittently.

### 100. How would you approach designing a file storage/sharing service (like Dropbox or Google Drive)?

**Key pieces:** separate the **metadata** (file names, folder structure, permissions, version history — a good fit for a relational or document database) from the **actual file content** (stored in a blob store like S3, referenced by the metadata, not embedded in the database). For sync, a common approach is **chunking** large files into fixed-size blocks, hashing each chunk, and only uploading/downloading chunks that actually changed (so editing one paragraph of a large document doesn't re-transfer the whole file). Other pieces worth discussing: conflict resolution when the same file is edited offline on two devices, and using notification/long-polling to tell other connected clients a file changed so they know to sync.

---

## Back-of-the-Envelope Estimation

### 101. Why do system design interviews ask for rough capacity estimates, and what do you actually calculate?

Estimating scale early (users, requests/second, storage growth) determines which parts of the design are even relevant — a system serving 100 requests/second has very different needs (probably doesn't need sharding at all) than one serving 1 million/second (almost certainly does). Typical estimates: **QPS** (queries per second, often derived from daily active users × actions per user, divided by seconds in a day, then multiplied for a peak-vs-average factor), and **storage** (average item size × number of items created per day × retention period).

### 102. Walk through a simple QPS/storage estimation example.

Say a service has 10 million daily active users, each posting on average twice a day, and each post is about 1 KB.

```
Writes/day = 10,000,000 users × 2 posts = 20,000,000 posts/day
Average write QPS = 20,000,000 / 86,400 seconds ≈ 230 writes/sec
Peak QPS (assume 3x average during peak hours) ≈ 700 writes/sec

Storage/day = 20,000,000 posts × 1 KB ≈ 20 GB/day
Storage/year ≈ 20 GB × 365 ≈ 7.3 TB/year (before replication factor or index overhead)
```

These rough numbers immediately tell you whether a single database can handle this (yes, comfortably, for this example) or whether you need to discuss sharding/read replicas from the start (you would, for a service two or three orders of magnitude larger).

### 103. What are a few "latency numbers every engineer should know" that are useful in these estimates?

Rough orders of magnitude worth having memorized (exact numbers vary by hardware/network, but the _relative_ gaps matter): an L1/L2 cache reference is nanoseconds; a main memory (RAM) reference is roughly 100 nanoseconds; reading 1 MB sequentially from memory is a few microseconds; a round trip within the same data center is roughly half a millisecond; reading 1 MB from SSD is tens of microseconds to low milliseconds; a round trip across continents (e.g. US to Europe) is on the order of 100+ milliseconds. The key takeaway interviewers look for isn't memorizing exact figures, but knowing that **memory ≪ SSD ≪ disk**, and **same-datacenter ≪ cross-region** by multiple orders of magnitude each — which is why caching and data locality matter so much.

---

## Must-Know Questions Checklist

### 1. Vertical vs horizontal scaling, and why horizontal scaling requires statelessness

### 2. Load balancing algorithms, and Layer 4 vs Layer 7

### 3. Cache-aside vs write-through vs write-back, and how to prevent a cache stampede

### 4. SQL vs NoSQL — when do you actually choose one over the other?

### 5. Replication vs sharding, and the common sharding strategies (with their trade-offs)

### 6. CAP theorem — explain it with a concrete example, not just the acronym

### 7. Message queue vs pub/sub, and at-least-once vs exactly-once delivery

### 8. Microservices trade-offs — what do you gain, and what new problems do you introduce?

### 9. Circuit breaker and Saga pattern — what specific failure does each prevent?

### 10. Rate limiting algorithms — token bucket vs leaky bucket vs sliding window

### 11. Consistent hashing — why it beats `hash(key) % N` when the cluster resizes

### 12. Walk through the full framework for a "design X" question end to end

### 13. Fan-out on write vs fan-out on read — walk through the news feed trade-off

### 14. Do a back-of-envelope QPS and storage estimate for a system of a given size
