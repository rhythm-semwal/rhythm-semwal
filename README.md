# Hi, I'm Rhythm 👋
 
Backend engineer with 8+ years building data platforms, ingestion pipelines and billing systems in **Ruby, Python and Java**. Currently a **Senior Member of Technical Staff at ThoughtSpot** in Bangalore. I like proving performance claims with reproducible benchmarks instead of repeating them.
 
📫 [08rhythm@gmail.com](mailto:08rhythm@gmail.com) · [LinkedIn](https://www.linkedin.com/in/kumar-rhythm-semwal-2143b0111)
 
---
 
## 💼 What I've built at work
 
- **Customer data deletion at petabyte scale (ThoughtSpot):** redesigned deletion across 46 data models and 5 external systems, reclaiming **3 PB of storage (~$220K/year)** with **~10x throughput**.
- **Multi-cloud ingestion layer (ThoughtSpot):** grew the import platform into one ingestion layer for Google Drive, OneDrive, Excel and flat files, connecting Analyst Studio to enterprise data sources.
- **Usage-based billing (ThoughtSpot):** built post-trial downgrades, signup with payment capture, paywall enforcement and seat-overage invoicing.
- **Kafka → Salesforce pipelines (BYJU'S):** built a generic platform service and Kafka streams that push user activity across products into Salesforce CRM and automate subscription provisioning.
- **Data migration (Knowledge Lens):** built a Databricks utility that moved ~200 tables from Aurora to S3, cutting runtime from **11 hours to 6**.
 
---
 
## ⭐ Featured projects
 
### [MySQL: UUID vs auto-increment primary keys](https://github.com/rhythm-semwal/mysql-uuid-vs-autoincrement)
A reproducible InnoDB benchmark at 5M rows. UUIDv4 keys were **5.5x slower to insert** and **70% larger on disk**, and the main cause was B+tree fragmentation, not the extra key bytes.
`Python` `MySQL` `InnoDB internals` `Benchmarking`
 
### [MySQL pagination: OFFSET vs deferred join vs keyset](https://github.com/rhythm-semwal/mysql-pagination-offset-vs-keyset)
Benchmarks four pagination strategies on MySQL 8.4. The textbook keyset query falls back to a full index scan and is **409x slower** than the `OR` rewrite, and under concurrent writes OFFSET **silently skips 7,000+ rows**.
`Python` `MySQL` `Query optimization` `Benchmarking`
 
### [Build Your Own Rate Limiter](https://github.com/rhythm-semwal/Build-Your-Own-Rate-Limiter)
A FastAPI service with four rate-limiting algorithms (**token bucket, fixed window, sliding window log, sliding window counter**), picked per request through a factory and applied per client IP.
`Python` `FastAPI` `System design`
 
### [Consistent Hashing](https://github.com/rhythm-semwal/Consistent-Hashing)
A hash ring with binary-search node lookup, placed next to naive modulo hashing to show why adding or removing a storage node moves only a small share of the keys.
`Python` `Distributed systems`
 
### [In-memory schema-style cache](https://github.com/rhythm-semwal/in-memory-schema-style-cache)
A small Ruby version of how Rails caches table schemas in process memory, covering memoization, preloading and cache invalidation.
`Ruby` `Rails internals` `Caching`
 
### [Hospital Management System API](https://github.com/rhythm-semwal/Hospital-Management-System)
A Flask REST API for patients, doctors, departments and appointments, with tests, a Dockerfile and a Postman collection.
`Python` `Flask` `SQLAlchemy` `Docker`
 
---
 
## 🛠 Tech I use
 
**Languages:** Ruby · Python · Java
**Frameworks:** Ruby on Rails · Flask · FastAPI · Spring Boot · MuleSoft
**Data & cloud:** PostgreSQL · MySQL · Apache Kafka · Elasticsearch · Databricks · AWS (S3, Aurora)
**APIs:** REST · GraphQL
 
