![Awesome In-Memory Database Engine](./assets/banner.svg)

<p align="left">
<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a><a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ⚡ Awesome-In-Memory-Database-Engine

## 🧠 Top In-Memory Database Engine Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Sub-Millisecond Key-Value & Document Stores, Distributed In-Memory Data Grids (IMDG), NewSQL HTAP Engines, Embedded RAM Databases & Persistence Snapshotting*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms / proprietary enterprise engines** and **open-source projects** for **In-Memory Database Engines**. These systems keep primary datasets directly in system RAM—delivering sub-millisecond read/write latency, lock-free multi-threaded concurrency, distributed memory partitioning, ACID/serializable transactions, pub/sub streaming, and optional AOF/RDB snapshotting for durability.



**Examples** include MongoDB In-Memory Storage Engine (Enterprise), Redis Enterprise (Redis Cloud), Memcached (Managed Cloud), Dragonfly Cloud, KeyDB, Hazelcast Viridian, Apache Ignite (GridGain), Aerospike Cloud, VoltDB (Volt Active Data), and SAP HANA Cloud (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for high-throughput key-value & multi-threaded cache engines (`Valkey`, `Dragonfly`, `KeyDB`, `Garnet`, `Memcached`, `Kvrocks`), distributed in-memory data grids & compute platforms (`Apache Ignite`, `Hazelcast`, `Apache Geode`), in-memory SQL & NewSQL engines (`DuckDB`, `SQLite :memory:`, `Tarantool`, `Memgraph`, `H2 Database`), and embeddable RAM/LSM storage engines (`LMDB`, `Moka`, `BadgerDB`) — ideal for backend architects, low-latency systems engineers, high-frequency trading/gaming developers, and SREs.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🚀 Open-Source GitHub Projects](#-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global in-memory database market is estimated at **$7.1 billion to $10.9 billion** (2025–2026) and is projected to grow at a **~13.7%–15.0% CAGR** through 2034–2035, driven by real-time AI inference, sub-millisecond microservices, and falling DRAM/CXL memory costs. The sector is **moderately fragmented** rather than winner-take-all: hyperscalers (AWS, Oracle, SAP) dominate enterprise and cloud-native workloads, while specialized vendors (MongoDB, Redis, Aerospike) and high-performance open-source engines (Valkey, Dragonfly, DuckDB) compete fiercely across caching, NewSQL, and embedded analytics.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS ElastiCache & MemoryDB](https://amazon.com)** | Fully managed in-memory caching and durable Valkey/Redis-compatible database services delivering microsecond read latency and Multi-AZ transactional durability. | ElastiCache: ~$0.012/hr (`cache.t4g.micro`, <$10/mo) or Serverless from ~$6/mo; MemoryDB: ~$0.04/hr (~$30/mo) | ElastiCache: 750 hrs/mo of `cache.t2.micro`/`t3.micro` free for 12 months; MemoryDB: 2-month free trial with 750 hrs/mo on `t4g.small` + 20 GB/mo data written | ~$716.9B annual revenue (Amazon, 2025) |
| **[Oracle TimesTen In-Memory Database](https://oracle.com)** | Memory-optimized relational database delivering microsecond SQL response times for mission-critical telecom, capital markets, and real-time operational applications. | Paid OCI hourly OCPU billing or commercial Processor/NUP licensing (after 16 GB XE limit) | TimesTen Express Edition (XE) free forever up to 16 GB database size (Classic) or 4x 16 GB elements (Scaleout); OCI Free Tier includes $300 credits for 30 days | ~$57.4B annual revenue (Oracle, FY2025) |
| **[SAP HANA Cloud](https://sap.com)** | Enterprise in-memory, column-oriented relational database management system uniting high-speed OLTP transactions, real-time OLAP analytics, and spatial/graph engines in RAM. | Consumption-based via SAP BTP Capacity Units (CUs) scaling by vCPU, RAM, and storage | SAP BTP Free Tier (`hana-free` plan) free forever with no expiry on active BTP account; 30-day Basic Trial on a shared tenant with sample data | ~$41.6B (€36.8B) annual revenue (SAP, 2025) |
| **[MongoDB In-Memory Storage Engine (MongoDB Enterprise)](https://mongodb.com)** | Enterprise MongoDB storage engine storing documents, indexes, and oplogs entirely in RAM for predictable, ultra-low-latency operational workloads with replica-set high availability. | Flex starts at $0.011/hr (~$8–$30/mo); Dedicated (M10+) starts at $0.08/hr (~$57/mo) | Atlas Free Tier (M0) free forever: 512 MB storage, shared vCPU/RAM, 100 ops/sec, 500 concurrent connections, 10 GB data transfer (pauses after 30 days idle) | ~$2.01B annual revenue (MongoDB, FY2025) |
| **[Redis Enterprise & Redis Cloud](https://redis.io)** | Managed in-memory database platform offering Active-Active geo-distribution, linear clustering, JSON/Search/TimeSeries/Vector modules, and sub-millisecond SLA performance. | Essentials starts at ~$5/mo (250 MB shared); Pro starts at $0.014/hr ($200/mo minimum) | Free forever tier: 30 MB memory, 100 ops/sec, 30 concurrent connections, 5 GB monthly bandwidth | ~$300M+ ARR / $2B valuation (Redis Inc.) |
| **[Aerospike Cloud](https://aerospike.com)** | Managed real-time NoSQL database platform utilizing a Hybrid Memory Architecture (RAM indexes + NVMe flash data) for predictable sub-millisecond latency at petabyte scale. | Resilient Cache (Small) indicative ~$3/hr (250 GB dataset, 2 AZs); Line-of-Business ~$34/hr | 60-day multi-node free trial; self-managed Community Edition free forever up to 8 nodes and 2.5 TB data | ~$42M–$45M est. ARR ($114M growth round) |
| **[GridGain Cloud (Enterprise Apache Ignite)](https://gridgain.com)** | Managed memory-centric distributed database and compute platform built on Apache Ignite providing ACID SQL transactions, colocated compute, and persistent memory tiers. | Managed clusters start at $1.98/hr (`r5.xlarge`, 4 vCPU, 30.5 GB RAM); Attached node monitoring from $0.11/hr | Time-bound PoC/evaluation via sales; self-hosted GridGain Community Edition & Apache Ignite free forever | ~$10M–$18.7M est. annual revenue (acquired by MariaDB in 2026) |
| **[Hazelcast Viridian (Hazelcast Cloud)](https://hazelcast.com)** | Fully managed cloud-native distributed in-memory data grid and stream processing platform engineered for sub-millisecond real-time data enrichment and caching. | Cloud Standard pay-as-you-go consumption billing based on auto-scaling storage and compute | 14-day free trial (Cloud Standard): single-member cluster, max 0.5 GiB storage, no scaling, no persistence | ~$9.2M est. annual revenue ($5M–$25M est. range) |
| **[Volt Active Data (VoltDB)](https://voltactivedata.com)** | Enterprise in-memory, ACID-compliant NewSQL database built on shared-nothing partitions for real-time telecom billing, fraud prevention, and streaming decisioning. | AWS Marketplace Enterprise Edition starts at $2.85/hr (+ infra); Pro tier ~$6,000/yr | Evaluation/demo access via request or hourly AWS pay-as-you-go testing | <$10M est. annual revenue ($48.6M total funding) |
| **[Dragonfly Cloud](https://dragonflydb.io)** | Managed cloud service for the multi-threaded, shared-nothing Dragonfly in-memory datastore delivering high throughput and lower memory footprints with full Redis/Memcached compatibility. | Standard instances start at $9–$11/GB/mo (~$36/mo basic); Business/Enterprise from $2,000/mo | $25 in free trial credits (no credit card required) or 3-month BYOC trial | ~$3.6M est. ARR (~$10M est. valuation; $21M total funding) |



## 🚀 Open-Source GitHub Projects

- **[Redis (`redis/redis`)](https://github.com/redis/redis)** [![GitHub Repo stars](https://img.shields.io/github/stars/redis/redis?style=social&color=white)](https://github.com/redis/redis/stargazers)  
  In-memory data structure store used as a distributed, in-memory key-value database, cache, and message broker with optional durability.

- **[Etcd (`etcd-io/etcd`)](https://github.com/etcd-io/etcd)** [![GitHub Repo stars](https://img.shields.io/github/stars/etcd-io/etcd?style=social&color=white)](https://github.com/etcd-io/etcd/stargazers)  
  CNCF graduated distributed, consistent in-memory/Raft key-value store powering Kubernetes cluster state and service discovery.

- **[DuckDB (`duckdb/duckdb`)](https://github.com/duckdb/duckdb)** [![GitHub Repo stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  MIT-licensed high-performance in-process analytical SQL database engine running vectorized columnar queries directly in application RAM (`:memory:`) with zero external dependencies.

- **[SurrealDB (`surrealdb/surrealdb`)](https://github.com/surrealdb/surrealdb)** [![GitHub Repo stars](https://img.shields.io/github/stars/surrealdb/surrealdb?style=social&color=white)](https://github.com/surrealdb/surrealdb/stargazers)  
  Scalable, distributed, collaborative, document-graph database for the real-time web with in-memory storage engine support.

- **[RocksDB (`facebook/rocksdb`)](https://github.com/facebook/rocksdb)** [![GitHub Repo stars](https://img.shields.io/github/stars/facebook/rocksdb?style=social&color=white)](https://github.com/facebook/rocksdb/stargazers)  
  Embeddable C++ key-value storage engine pairing in-memory memtables and block caches with fast SSD persistence.

- **[Dragonfly (`dragonflydb/dragonfly`)](https://github.com/dragonflydb/dragonfly)** [![GitHub Repo stars](https://img.shields.io/github/stars/dragonflydb/dragonfly?style=social&color=white)](https://github.com/dragonflydb/dragonfly/stargazers)  
  BSL-1.1 modern multi-threaded, shared-nothing in-memory datastore written in C++ drop-in compatible with Redis and Memcached APIs offering up to 25x higher throughput and 30% lower RAM usage.

- **[Valkey (`valkey-io/valkey`)](https://github.com/valkey-io/valkey)** [![GitHub Repo stars](https://img.shields.io/github/stars/valkey-io/valkey?style=social&color=white)](https://github.com/valkey-io/valkey/stargazers)  
  BSD-3-Clause Linux Foundation open-source high-performance key-value and data-structure store forked from Redis featuring multi-threaded I/O, clustering, Lua/Wasm scripting, and RDB/AOF persistence.

- **[QuestDB (`questdb/questdb`)](https://github.com/questdb/questdb)** [![GitHub Repo stars](https://img.shields.io/github/stars/questdb/questdb?style=social&color=white)](https://github.com/questdb/questdb/stargazers)  
  High-performance open-source time-series database engineered for ultra-low-latency ingestion and fast SQL analytics.

- **[TiKV (`tikv/tikv`)](https://github.com/tikv/tikv)** [![GitHub Repo stars](https://img.shields.io/github/stars/tikv/tikv?style=social&color=white)](https://github.com/tikv/tikv/stargazers)  
  CNCF graduated distributed transactional key-value database written in Rust with Raft consensus and ACID compliance.

- **[BadgerDB (`dgraph-io/badger`)](https://github.com/dgraph-io/badger)** [![GitHub Repo stars](https://img.shields.io/github/stars/dgraph-io/badger?style=social&color=white)](https://github.com/dgraph-io/badger/stargazers)  
  Embeddable Go key-value database designed for fast in-memory/SSD workloads using LSM-trees.

- **[Memcached (`memcached/memcached`)](https://github.com/memcached/memcached)** [![GitHub Repo stars](https://img.shields.io/github/stars/memcached/memcached?style=social&color=white)](https://github.com/memcached/memcached/stargazers)  
  BSD-3-Clause industry-standard distributed memory object caching system engineered for extreme simplicity, multi-threaded slab allocation, and massive horizontal web scaling.

- **[KeyDB (`Snapchat/KeyDB`)](https://github.com/Snapchat/KeyDB)** [![GitHub Repo stars](https://img.shields.io/github/stars/Snapchat/KeyDB?style=social&color=white)](https://github.com/Snapchat/KeyDB/stargazers)  
  BSD-3-Clause high-performance multithreaded fork of Redis maintained by Snap Inc. featuring Active-Active replication, FLASH storage support, and sub-millisecond latency.

- **[Garnet (`microsoft/garnet`)](https://github.com/microsoft/garnet)** [![GitHub Repo stars](https://img.shields.io/github/stars/microsoft/garnet?style=social&color=white)](https://github.com/microsoft/garnet/stargazers)  
  MIT-licensed high-performance remote cache-store from Microsoft Research built on Tsavorite supporting Redis RESP protocol, multi-threaded lock-free execution, and tiered RAM/SSD storage.

- **[SQLite (`sqlite/sqlite`)](https://github.com/sqlite/sqlite)** [![GitHub Repo stars](https://img.shields.io/github/stars/sqlite/sqlite?style=social&color=white)](https://github.com/sqlite/sqlite/stargazers)  
  Public-domain ubiquitous embedded relational SQL engine supporting ultra-fast `:memory:` and shared-cache in-RAM databases for testing, edge state, and local processing.

- **[DiceDB (`DiceDB/dice`)](https://github.com/DiceDB/dice)** [![GitHub Repo stars](https://img.shields.io/github/stars/DiceDB/dice?style=social&color=white)](https://github.com/DiceDB/dice/stargazers)  
  BSD-3-Clause reactive, multi-threaded, Redis-compatible in-memory database built in Go with real-time query subscriptions.

- **[Ristretto (`dgraph-io/ristretto`)](https://github.com/dgraph-io/ristretto)** [![GitHub Repo stars](https://img.shields.io/github/stars/dgraph-io/ristretto?style=social&color=white)](https://github.com/dgraph-io/ristretto/stargazers)  
  High-performance, memory-bound Go cache library with TinyLFU admission and SampledLFU eviction policies.

- **[Hazelcast Platform (`hazelcast/hazelcast`)](https://github.com/hazelcast/hazelcast)** [![GitHub Repo stars](https://img.shields.io/github/stars/hazelcast/hazelcast?style=social&color=white)](https://github.com/hazelcast/hazelcast/stargazers)  
  Apache-2.0 distributed in-memory data grid (IMDG) and stream processing engine providing partitioned maps, distributed locks, SQL querying, and real-time event pipelines.

- **[Pika (`OpenAtomFoundation/pika`)](https://github.com/OpenAtomFoundation/pika)** [![GitHub Repo stars](https://img.shields.io/github/stars/OpenAtomFoundation/pika?style=social&color=white)](https://github.com/OpenAtomFoundation/pika/stargazers)  
  Redis-protocol-compatible large-capacity key-value store designed for workloads exceeding single-node RAM limits.

- **[Memgraph (`memgraph/memgraph`)](https://github.com/memgraph/memgraph)** [![GitHub Repo stars](https://img.shields.io/github/stars/memgraph/memgraph?style=social&color=white)](https://github.com/memgraph/memgraph/stargazers)  
  BSL-1.1 / open-source high-performance in-memory C++ property graph database compatible with Cypher and Neo4j drivers for real-time streaming graph analytics.

- **[H2 Database (`h2database/h2database`)](https://github.com/h2database/h2database)** [![GitHub Repo stars](https://img.shields.io/github/stars/h2database/h2database?style=social&color=white)](https://github.com/h2database/h2database/stargazers)  
  MPL-2.0 / EPL-1.0 lightweight, fast Java SQL database engine widely used in embedded and pure in-memory modes with JDBC support and browser console.

- **[Redka (`nalgeon/redka`)](https://github.com/nalgeon/redka)** [![GitHub Repo stars](https://img.shields.io/github/stars/nalgeon/redka?style=social&color=white)](https://github.com/nalgeon/redka/stargazers)  
  BSD-3-Clause lightweight Redis-compatible in-memory and disk-backed database built in Go on top of SQLite providing ACID transactions and SQL inspectability.

- **[Apache Kvrocks (`apache/kvrocks`)](https://github.com/apache/kvrocks)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/kvrocks?style=social&color=white)](https://github.com/apache/kvrocks/stargazers)  
  Apache-2.0 distributed key-value NoSQL database compatible with the Redis protocol using RocksDB to overcome pure-RAM capacity limits while preserving low-latency caching.

- **[Tarantool (`tarantool/tarantool`)](https://github.com/tarantool/tarantool)** [![GitHub Repo stars](https://img.shields.io/github/stars/tarantool/tarantool?style=social&color=white)](https://github.com/tarantool/tarantool/stargazers)  
  BSD-2-Clause open-source in-memory computing platform combining a high-speed NoSQL/SQL database engine with an embedded Lua/C application server and WAL durability.

- **[LMDB - Lightning Memory-Mapped Database (`LMDB/lmdb`)](https://github.com/LMDB/lmdb)** [![GitHub Repo stars](https://img.shields.io/github/stars/LMDB/lmdb?style=social&color=white)](https://github.com/LMDB/lmdb/stargazers)  
  OpenLDAP-licensed ultra-fast, memory-mapped B+tree transactional key-value library delivering zero-copy RAM read speeds with full ACID crash resilience.

- **[Moka (`moka-rs/moka`)](https://github.com/moka-rs/moka)** [![GitHub Repo stars](https://img.shields.io/github/stars/moka-rs/moka?style=social&color=white)](https://github.com/moka-rs/moka/stargazers)  
  MIT / Apache-2.0 high-concurrency, TinyLFU eviction-policy in-process memory cache library for Rust applications needing nanosecond local lookups.

- **[Apache Geode (`apache/geode`)](https://github.com/apache/geode)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/geode?style=social&color=white)](https://github.com/apache/geode/stargazers)  
  Apache-2.0 low-latency, high-concurrency distributed in-memory data management platform featuring continuous querying, WAN replication, and OQL object querying.

- **[Aerospike Community Edition (`aerospike/aerospike-server`)](https://github.com/aerospike/aerospike-server)** [![GitHub Repo stars](https://img.shields.io/github/stars/aerospike/aerospike-server?style=social&color=white)](https://github.com/aerospike/aerospike-server/stargazers)  
  AGPL-3.0 high-throughput distributed NoSQL database combining in-memory primary indexes with flash-optimized storage.

- **[Apache Ignite (`apache/ignite-3`)](https://github.com/apache/ignite-3)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/ignite-3?style=social&color=white)](https://github.com/apache/ignite-3/stargazers)  
  Apache-2.0 distributed memory-centric database and compute grid supporting distributed ACID SQL transactions, key-value APIs, colocated compute, and persistent memory tiers.

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-In-Memory-Database-Engine&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-In-Memory-Database-Engine&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-In-Memory-Database-Engine&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-In-Memory-Database-Engine&type=date&legend=top-left)

## 💖 Support

Thank you for visiting this repository! If you found this curated list helpful, please consider **starring ⭐**, **forking 🍴**, and **sharing 📢** it with your network.

☕ You can also support my work by buying me a coffee via my **[GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)**.
