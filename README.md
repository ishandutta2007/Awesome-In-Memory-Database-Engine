# Awesome-In-Memory-Database-Engine

# Top In-Memory Database Engine Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Sub-Millisecond Key-Value & Document Stores, Distributed In-Memory Data Grids (IMDG), NewSQL HTAP Engines, Embedded RAM Databases & Persistence Snapshotting*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms / proprietary enterprise engines** and **open-source projects** for **In-Memory Database Engines**. These systems keep primary datasets directly in system RAM—delivering sub-millisecond read/write latency, lock-free multi-threaded concurrency, distributed memory partitioning, ACID/serializable transactions, pub/sub streaming, and optional AOF/RDB snapshotting for durability.

**Examples** include MongoDB In-Memory Storage Engine (Enterprise), Redis Enterprise (Redis Cloud), Memcached (Managed Cloud), Dragonfly Cloud, KeyDB, Hazelcast Viridian, Apache Ignite (GridGain), Aerospike Cloud, VoltDB (Volt Active Data), and SAP HANA Cloud (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for high-throughput key-value & multi-threaded cache engines (`Valkey`, `Dragonfly`, `KeyDB`, `Garnet`, `Memcached`, `Kvrocks`), distributed in-memory data grids & compute platforms (`Apache Ignite`, `Hazelcast`, `Apache Geode`), in-memory SQL & NewSQL engines (`DuckDB`, `SQLite :memory:`, `Tarantool`, `Memgraph`, `H2 Database`), and embeddable RAM/LSM storage engines (`LMDB`, `Moka`, `BadgerDB`) — ideal for backend architects, low-latency systems engineers, high-frequency trading/gaming developers, and SREs.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[MongoDB In-Memory Storage Engine (MongoDB Enterprise)](https://mongodb.com)**  
  Enterprise MongoDB storage engine storing documents, indexes, and oplogs entirely in RAM for predictable, ultra-low-latency operational workloads with replica-set high availability.

- **[Redis Enterprise & Redis Cloud](https://redis.io)**  
  Managed in-memory database platform offering Active-Active geo-distribution, linear clustering, JSON/Search/TimeSeries/Vector modules, and sub-millisecond SLA performance.

- **[Dragonfly Cloud](https://dragonflydb.io)**  
  Managed cloud service for the multi-threaded, shared-nothing Dragonfly in-memory datastore delivering high throughput and lower memory footprints with full Redis/Memcached compatibility.

- **[Hazelcast Viridian (Hazelcast Cloud)](https://hazelcast.com)**  
  Fully managed cloud-native distributed in-memory data grid and stream processing platform engineered for sub-millisecond real-time data enrichment and caching.

- **[GridGain Cloud (Enterprise Apache Ignite)](https://gridgain.com)**  
  Managed memory-centric distributed database and compute platform built on Apache Ignite providing ACID SQL transactions, colocated compute, and persistent memory tiers.

- **[Aerospike Cloud](https://aerospike.com)**  
  Managed real-time NoSQL database platform utilizing a Hybrid Memory Architecture (RAM indexes + NVMe flash data) for predictable sub-millisecond latency at petabyte scale.

- **[Volt Active Data (VoltDB)](https://voltactivedata.com)**  
  Enterprise in-memory, ACID-compliant NewSQL database built on shared-nothing partitions for real-time telecom billing, fraud prevention, and streaming decisioning.

- **[SAP HANA Cloud](https://sap.com)**  
  Enterprise in-memory, column-oriented relational database management system uniting high-speed OLTP transactions, real-time OLAP analytics, and spatial/graph engines in RAM.

- **[AWS ElastiCache & MemoryDB](https://amazon.com)**  
  Fully managed in-memory caching and durable Valkey/Redis-compatible database services delivering microsecond read latency and Multi-AZ transactional durability.

- **[Oracle TimesTen In-Memory Database](https://oracle.com)**  
  Memory-optimized relational database delivering microsecond SQL response times for mission-critical telecom, capital markets, and real-time operational applications.

## Open-Source GitHub Projects

- **[Valkey (`valkey-io/valkey`)](https://github.com)**  
  BSD-3-Clause Linux Foundation open-source high-performance key-value and data-structure store forked from Redis featuring multi-threaded I/O, clustering, Lua/Wasm scripting, and RDB/AOF persistence.

- **[Dragonfly (`dragonflydb/dragonfly`)](https://github.com)**  
  BSL-1.1 modern multi-threaded, shared-nothing in-memory datastore written in C++ drop-in compatible with Redis and Memcached APIs offering up to 25x higher throughput and 30% lower RAM usage.

- **[Garnet (`microsoft/garnet`)](https://github.com)**  
  MIT-licensed high-performance remote cache-store from Microsoft Research built on Tsavorite supporting Redis RESP protocol, multi-threaded lock-free execution, and tiered RAM/SSD storage.

- **[KeyDB (`Snapchat/KeyDB`)](https://github.com)**  
  BSD-3-Clause high-performance multithreaded fork of Redis maintained by Snap Inc. featuring Active-Active replication, FLASH storage support, and sub-millisecond latency.

- **[Memcached (`memcached/memcached`)](https://github.com)**  
  BSD-3-Clause industry-standard distributed memory object caching system engineered for extreme simplicity, multi-threaded slab allocation, and massive horizontal web scaling.

- **[Apache Ignite (`apache/ignite-3`)](https://github.com)**  
  Apache-2.0 distributed memory-centric database and compute grid supporting distributed ACID SQL transactions, key-value APIs, colocated compute, and persistent memory tiers.

- **[Hazelcast Platform (`hazelcast/hazelcast`)](https://github.com)**  
  Apache-2.0 distributed in-memory data grid (IMDG) and stream processing engine providing partitioned maps, distributed locks, SQL querying, and real-time event pipelines.

- **[Tarantool (`tarantool/tarantool`)](https://github.com)**  
  BSD-2-Clause open-source in-memory computing platform combining a high-speed NoSQL/SQL database engine with an embedded Lua/C application server and WAL durability.

- **[Apache Geode (`apache/geode`)](https://github.com)**  
  Apache-2.0 low-latency, high-concurrency distributed in-memory data management platform featuring continuous querying, WAN replication, and OQL object querying.

- **[Memgraph (`memgraph/memgraph`)](https://github.com)**  
  BSL-1.1 / open-source high-performance in-memory C++ property graph database compatible with Cypher and Neo4j drivers for real-time streaming graph analytics.

- **[DuckDB (`duckdb/duckdb`)](https://github.com)**  
  MIT-licensed high-performance in-process analytical SQL database engine running vectorized columnar queries directly in application RAM (`:memory:`) with zero external dependencies.

- **[SQLite (`sqlite/sqlite`)](https://github.com)**  
  Public-domain ubiquitous embedded relational SQL engine supporting ultra-fast `:memory:` and shared-cache in-RAM databases for testing, edge state, and local processing.

- **[H2 Database (`h2database/h2database`)](https://github.com)**  
  MPL-2.0 / EPL-1.0 lightweight, fast Java SQL database engine widely used in embedded and pure in-memory modes with JDBC support and browser console.

- **[Apache Kvrocks (`apache/kvrocks`)](https://github.com)**  
  Apache-2.0 distributed key-value NoSQL database compatible with the Redis protocol using RocksDB to overcome pure-RAM capacity limits while preserving low-latency caching.

- **[LMDB - Lightning Memory-Mapped Database (`LMDB/lmdb`)](https://github.com)**  
  OpenLDAP-licensed ultra-fast, memory-mapped B+tree transactional key-value library delivering zero-copy RAM read speeds with full ACID crash resilience.

- **[Redka (`nalgeon/redka`)](https://github.com)**  
  BSD-3-Clause lightweight Redis-compatible in-memory and disk-backed database built in Go on top of SQLite providing ACID transactions and SQL inspectability.

- **[Moka (`moka-rs/moka`) & Ristretto (`dgraph-io/ristretto`)](https://github.com)**  
  MIT / Apache-2.0 high-concurrency, TinyLFU eviction-policy in-process memory cache libraries for Rust and Go applications needing nanosecond local lookups.

### Additional Strong Open-Source Options

- **[Aerospike Community Edition (`aerospike/aerospike-server`)](https://github.com)** for an AGPL-3.0 high-throughput distributed NoSQL database combining in-memory primary indexes with flash-optimized storage.
- **[DiceDB (`DiceDB/dice`)](https://github.com)** for a BSD-3-Clause reactive, multi-threaded, Redis-compatible in-memory database built in Go with real-time query subscriptions.
- **[Pika (`OpenAtomFoundation/pika`)](https://github.com)** for a Redis-protocol-compatible large-capacity key-value store designed for workloads exceeding single-node RAM limits.
- **[Etcd (`etcd-io/etcd`)](https://github.com)** for a CNCF graduated distributed, consistent in-memory/Raft key-value store powering Kubernetes cluster state and service discovery.
- **[BadgerDB (`dgraph-io/badger`)](https://github.com)** and **[RocksDB (`facebook/rocksdb`)](https://github.com)** for embeddable C++/Go key-value storage engines pairing in-memory memtables and block caches with SSD persistence.
