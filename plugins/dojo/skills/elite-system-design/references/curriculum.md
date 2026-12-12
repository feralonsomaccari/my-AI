# Curriculum

Concept modules first, each mapped to DDIA chapters (1st edition numbering), then classic design problems in rising difficulty. Each concept module ends with a quiz and a short design drill. From module 4 on, add a full whiteboard session every few sessions.

## Concept modules

### 1. Foundations and the framework
- Concepts: the design framework, functional vs non-functional requirements, reliability, scalability, maintainability, latency vs throughput, percentiles (p50/p99), back-of-envelope math (powers of two, latency numbers, QPS and storage estimates).
- DDIA: Ch 1.
- Drill: estimate QPS and storage for a photo-sharing app.

### 2. Data models and storage
- Concepts: relational vs document vs graph, SQL vs NoSQL trade-offs, indexes, B-trees vs LSM-trees, OLTP vs OLAP, column stores, choosing a database for an access pattern.
- DDIA: Ch 2, 3.
- Drill: pick and justify the store for a chat app's messages.

### 3. Encoding and communication
- Concepts: REST vs gRPC vs GraphQL, JSON vs Protobuf/Avro, schema evolution, sync vs async, message queues vs logs, idempotency.
- DDIA: Ch 4.
- Drill: design the API and events for an order service.

### 4. Replication
- Concepts: leader-follower, multi-leader, leaderless, replication lag, read-your-writes, quorums, failover and split brain.
- DDIA: Ch 5. Paper: Dynamo.
- Drill: what happens when the leader dies mid-write?

### 5. Partitioning (sharding)
- Concepts: key-range vs hash partitioning, consistent hashing, hot keys and skew, secondary indexes, rebalancing, request routing.
- DDIA: Ch 6. Paper: Bigtable.
- Drill: shard a users table at 1B users; handle a celebrity hot key.

### 6. Transactions and consistency
- Concepts: ACID, isolation levels, lost updates, write skew, distributed transactions and 2PC, sagas, linearizability vs eventual consistency, CAP and PACELC, consensus (Raft), leases, fencing tokens.
- DDIA: Ch 7, 8, 9. Papers: Raft, Spanner.
- Drill: design a seat booking flow that never double-books.

### 7. Building blocks
- Concepts: load balancers (L4 vs L7), caching (cache-aside, write-through, eviction, invalidation, stampedes), CDNs, rate limiting algorithms, unique ID generation, blob storage, search indexes, monitoring and alerting.
- DDIA: Ch 1, 11 (parts). Practical staples rather than book-heavy.
- Drill: add a cache to a read-heavy service; handle a stampede.

### 8. Batch and stream processing
- Concepts: MapReduce, batch pipelines, event streams, Kafka-style logs, change data capture, event sourcing, exactly-once vs at-least-once, windowing.
- DDIA: Ch 10, 11, 12. Papers: MapReduce, Kafka.
- Drill: count video views in near real time at scale.

## Classic design problems

Do these as drills first, then as full whiteboard sessions. Rough order of difficulty:

1. URL shortener
2. Rate limiter
3. Key-value store
4. Unique ID generator
5. Pastebin / file storage (Dropbox-like)
6. News feed
7. Chat / messaging app
8. Notification system
9. Web crawler
10. Search autocomplete
11. Video streaming platform
12. Ride sharing / proximity service
13. Distributed job scheduler
14. Payment system
15. Collaborative document editor

For each, the coach should know the usual deep dives (e.g. feed: fan-out on write vs read and the celebrity problem; chat: delivery guarantees, presence, ordering) and steer the session there.

## Other sources
- Free: System Design Primer (GitHub), company engineering blogs (Netflix, Uber, Discord, Stripe).
- Papers: Dynamo, Bigtable, GFS, MapReduce, Spanner, Raft, Kafka.
