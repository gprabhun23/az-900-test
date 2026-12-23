# AZ-305 Part 203 — Design Data Storage and Data Integration Solutions

**Covers:** Relational, NoSQL, and unstructured storage design plus data integration and analytics service selection (SQL, Cosmos DB, Redis, Storage, Files, NetApp, Elastic SAN, disks, ADF, Synapse, Fabric, Databricks, Stream Analytics, Event Hubs, Data Explorer, Purview, Power BI).

---

## 3.1 Choosing a Relational Platform

**Q3355.** What is the main difference between Azure SQL Database, SQL Managed Instance, and SQL Server on Azure VMs in terms of management responsibility?
**A:** Azure SQL Database and Managed Instance are PaaS where Microsoft handles patching, backups, and HA. SQL on VMs is IaaS where you manage the OS, SQL Server patching, and HA design, but you get full control.

**Q3356.** A company is migrating a SQL Server application that uses SQL Server Agent jobs, cross-database queries, and linked servers. They want PaaS with minimal code changes. What do you recommend?
**A:** SQL Managed Instance, because it offers near 100 percent compatibility with the SQL Server engine including instance-scoped features. Azure SQL Database single database lacks SQL Agent and true cross-database queries.

**Q3357.** A new cloud-native app needs a single relational database with the lowest administration effort and no instance-level features. Which option fits?
**A:** Azure SQL Database. It is the most fully managed option and avoids paying for instance-level capabilities you do not need.

**Q3358.** A legacy application requires SQL Server Reporting Services and Analysis Services on the same server plus OS-level access for a third-party agent. Which platform is required?
**A:** SQL Server on Azure VMs. Only IaaS gives OS access and lets you install SSRS, SSAS, and custom agents on the host.

**Q3359.** What is the benefit of the SQL IaaS Agent extension for SQL Server on Azure VMs?
**A:** It enables automated patching, automated backup, portal management, and license type flexibility such as Azure Hybrid Benefit. It reduces the admin burden of running SQL Server on VMs.

**Q3360.** How is SQL Managed Instance network-isolated compared with Azure SQL Database?
**A:** Managed Instance is deployed natively into a dedicated delegated subnet in your virtual network with a private IP. Azure SQL Database is reached by a public endpoint by default or by a private endpoint.

**Q3361.** Which Azure SQL option lets you run a database up to 128 TB with rapid scale and near-instant backups?
**A:** Azure SQL Database Hyperscale. Its distributed page server architecture decouples compute from storage, so size and restore time are not tied.

**Q3362.** A SQL Server failover cluster instance (FCI) must be built on Azure VMs for an app that needs shared storage. What are the supported shared storage choices?
**A:** Azure shared disks (Premium SSD or Ultra), Premium file shares, or Storage Spaces Direct. FCI is only possible on SQL on VMs, not on PaaS offerings.

**Q3363.** A team wants to keep a SQL Server on-premises primary and add an Azure replica for DR and read offloading without a full migration. Which feature supports this for SQL Managed Instance?
**A:** The Managed Instance link, which replicates databases from SQL Server to Managed Instance using distributed availability groups. It also supports a low-downtime migration path.

**Q3364.** What tool and service should be used to assess readiness and perform an online migration of SQL Server databases to Azure SQL?
**A:** Azure Migrate or the Azure SQL migration extension in Azure Data Studio, which uses Azure Database Migration Service. They support assessments, SKU recommendations, and online migration with minimal downtime.

**Q3365.** A SaaS vendor hosts hundreds of small tenant databases with unpredictable, non-overlapping usage peaks. How do you minimize cost?
**A:** Put the databases in an elastic pool so they share a pool of eDTUs or vCores. Individually provisioning each database for its peak would waste money.

**Q3366.** When is an elastic pool a poor choice?
**A:** When many databases peak at the same time, because the pool must be sized for combined peaks. A single high-utilization database is also better served by its own compute size.

**Q3367.** What is the maximum size consideration that makes Hyperscale preferable over General Purpose for Azure SQL Database?
**A:** General Purpose and Business Critical top out near 4 TB for a single database, while Hyperscale goes to 128 TB. Large databases that would exceed 4 TB need Hyperscale.

**Q3368.** Which Azure SQL deployment option gives you a fixed-capacity pool of resources shared by multiple instance databases in a VNet-injected environment?
**A:** SQL Managed Instance, where all databases in the instance share the instance's vCores and storage. An elastic pool applies only to Azure SQL Database.

**Q3369.** An ISV needs to isolate each customer's data with a database per tenant and still run central schema updates. Which Azure SQL tooling helps?
**A:** Elastic database tools (client library, elastic jobs, and the shard map manager) with elastic pools. They support multi-tenant database-per-tenant patterns and cross-database job execution.

**Q3370.** Which statement about Elastic Jobs in Azure SQL Database is correct?
**A:** Elastic jobs run T-SQL across many databases or an elastic pool on a schedule, replacing SQL Agent that Azure SQL Database does not have. They need a job database and agent.

## 3.2 Purchasing Models, Tiers, and Scaling

**Q3371.** What is the difference between the DTU and vCore purchasing models?
**A:** DTU bundles compute, memory, and IO into a single blended unit with simple fixed tiers. vCore lets you choose compute and storage independently, offers serverless and Hyperscale, and supports Azure Hybrid Benefit.

**Q3372.** Which purchasing model supports Azure Hybrid Benefit and reserved capacity for Azure SQL Database?
**A:** The vCore model. The DTU model does not support Azure Hybrid Benefit.

**Q3373.** What are the General Purpose, Business Critical, and Hyperscale tiers differentiated by?
**A:** General Purpose uses remote storage for budget workloads, Business Critical uses local SSD with an Always On replica set for low latency and high resilience, and Hyperscale uses distributed page servers for very large databases and fast scale.

**Q3374.** A mission-critical OLTP database needs the lowest storage latency and a built-in readable secondary at no extra cost. Which tier?
**A:** Business Critical. It uses local SSD storage and includes a readable secondary replica that can be used for read scale-out.

**Q3375.** What is read scale-out in Azure SQL Database?
**A:** It routes read-only workloads to a replica by adding ApplicationIntent=ReadOnly to the connection string. It is included in Business Critical and Premium, and Hyperscale has readable HA and named replicas.

**Q3376.** A reporting workload is slowing OLTP performance on a Business Critical database. What is the least effort fix?
**A:** Use read scale-out by connecting reporting tools with ApplicationIntent=ReadOnly. No extra replica needs to be created and there is no extra cost.

**Q3377.** When does serverless compute make the most sense for Azure SQL Database?
**A:** For intermittent, unpredictable workloads such as dev/test, where compute auto-scales within a min and max vCore range and can auto-pause. You pay per second for compute used and storage only while paused.

**Q3378.** What is a drawback of auto-pause in serverless General Purpose?
**A:** The first connection after a pause incurs a resume delay, so latency-sensitive production apps may not tolerate it. Steady 24x7 workloads are cheaper on provisioned compute.

**Q3379.** A database is used heavily and consistently 24 hours per day. Which compute tier minimizes cost?
**A:** Provisioned compute, ideally with reserved capacity. Serverless billing per vCore-second costs more than provisioned for constant load.

**Q3380.** How do you reduce licensing cost for Azure SQL if the company owns SQL Server licenses with Software Assurance?
**A:** Apply Azure Hybrid Benefit with the vCore model. It reduces the compute price by removing the SQL license portion.

**Q3381.** What is the typical approach for scaling an Azure SQL Database up or down?
**A:** Scale vertically by changing the service tier or compute size, which is an online operation with a brief connection drop at the end. For horizontal scale, use read replicas, sharding, or Hyperscale named replicas.

**Q3382.** What is database sharding and when is it relevant on Azure SQL?
**A:** Sharding horizontally partitions data across multiple databases by a shard key, managed with the elastic database client library and shard map manager. It is used when data or throughput exceeds a single database limit.

**Q3383.** What are Hyperscale named replicas used for?
**A:** They are independently scalable read-only replicas, each with its own endpoint, used to isolate different read workloads such as BI or per-customer reporting. They share the same page servers, so no data copy is needed.

**Q3384.** What is the default retention for point-in-time restore in Azure SQL Database and how long can long-term retention keep backups?
**A:** PITR defaults to 7 days and can be configured from 1 to 35 days. Long-term retention can keep weekly, monthly, and yearly full backups for up to 10 years.

**Q3385.** A regulator requires that database backups be kept for 7 years at lowest cost. What do you configure?
**A:** Long-term retention (LTR) policies on the database, which store full backups in Blob storage for up to 10 years. Extending PITR is limited to 35 days.

**Q3386.** What backup storage redundancy option protects Azure SQL backups against a regional outage?
**A:** Geo-redundant (GRS) or geo-zone-redundant (GZRS) backup storage, which enables geo-restore in another region. LRS and ZRS keep backups only within the primary region.

**Q3387.** How do you design for zone-level resilience in Azure SQL Database?
**A:** Enable zone redundancy on General Purpose, Business Critical, or Hyperscale, which spreads replicas across availability zones. It protects against a datacenter failure without needing a second region.

**Q3388.** An app needs automatic regional failover with an unchanged connection string for an Azure SQL Database. What do you use?
**A:** An auto-failover group, which provides read-write and read-only listener endpoints that follow the primary. Active geo-replication alone requires the app to handle redirection to the new primary.

## 3.3 Relational Security and Governance

**Q3389.** What does Transparent Data Encryption (TDE) protect against?
**A:** It encrypts data files, logs, and backups at rest, protecting against theft of storage media. It does not protect data from authorized queries or data in transit.

**Q3390.** What is the default TDE key configuration for Azure SQL Database, and when would you change it?
**A:** TDE is enabled by default with a service-managed key. You change to customer-managed key (BYOK) in Azure Key Vault when policy requires control of the key lifecycle and the ability to revoke access.

**Q3391.** What does Always Encrypted protect against that TDE does not?
**A:** It protects sensitive columns from high-privileged users such as DBAs and cloud operators, because encryption and decryption occur in the client driver and keys never reach the server. TDE only covers data at rest on disk.

**Q3392.** Where should Always Encrypted column master keys be stored in Azure?
**A:** In Azure Key Vault or Managed HSM, accessed by the client application. They must not be accessible to the database engine.

**Q3393.** Which feature allows richer operations such as pattern matching and range comparisons on Always Encrypted data?
**A:** Always Encrypted with secure enclaves, which processes the data in-place inside a protected enclave on the server. Plain Always Encrypted only supports equality on deterministic encryption.

**Q3394.** What is Dynamic Data Masking and is it a strong security boundary?
**A:** It obfuscates column values in query results for non-privileged users by using masking rules, for example showing only the last four digits of a card. It is not a security boundary because data is still stored unmasked and users with UNMASK see it.

**Q3395.** A support team should see only the last four digits of a card number but must not need app changes. What do you use?
**A:** Dynamic Data Masking with a partial mask function. It is applied at the database level without code changes.

**Q3396.** A sales app must make sure each salesperson sees only their own region's rows in a shared table. Which feature?
**A:** Row-level security, which uses a security predicate and policy to filter rows transparently per user. Dynamic Data Masking changes values, not which rows are visible.

**Q3397.** What does Azure SQL Ledger provide?
**A:** Tamper-evidence for data using cryptographically chained blocks and database digests, with updatable and append-only ledger tables. Digests can be stored in Azure Confidential Ledger or immutable Blob storage so tampering can be detected.

**Q3398.** Multiple parties need to prove that financial records in Azure SQL were not altered, including by a DBA. What do you recommend?
**A:** Ledger tables with digest storage in a separate immutable location. It enables verification without moving to a blockchain network.

**Q3399.** What does Microsoft Defender for SQL include?
**A:** Vulnerability assessment for misconfiguration and Advanced Threat Protection that detects SQL injection, anomalous access, and brute force. It is part of Defender for Cloud.

**Q3400.** Where can Azure SQL auditing send logs?
**A:** To an Azure Storage account, a Log Analytics workspace, or Event Hubs. Auditing tracks database events for compliance and investigation.

**Q3401.** What is the recommended authentication method for apps connecting to Azure SQL from Azure services?
**A:** Microsoft Entra authentication with a managed identity, which removes stored passwords. SQL authentication requires secrets to be managed and rotated.

**Q3402.** How can you enforce that no SQL logins are used on an Azure SQL logical server?
**A:** Enable Microsoft Entra-only authentication, which disables SQL authentication including the server admin login. This ensures MFA and Conditional Access can apply.

**Q3403.** How do you stop Azure SQL Database from being accessed over the public internet?
**A:** Create a private endpoint and disable public network access on the logical server. Firewall rules alone leave the public endpoint present.

**Q3404.** What does the Data Discovery and Classification feature do in Azure SQL?
**A:** It scans columns to find and label sensitive data, such as financial or PII, with sensitivity labels and shows it in reports and audit logs. It aids compliance and integrates with Microsoft Purview.

## 3.4 Open-Source Relational Services and Relational DR

**Q3405.** Which Azure service should you choose for a new PostgreSQL workload that needs zone-redundant HA and managed maintenance?
**A:** Azure Database for PostgreSQL Flexible Server. Single Server is retired, and Flexible Server supports zone-redundant HA, burstable to memory-optimized compute, and stop/start.

**Q3406.** What do same-zone HA and zone-redundant HA mean for Flexible Server?
**A:** Both keep a standby with automatic failover. Same-zone places the standby in the same zone, while zone-redundant puts it in a different availability zone, protecting against zone failure.

**Q3407.** How do you scale reads for Azure Database for PostgreSQL Flexible Server?
**A:** Create read replicas, which use asynchronous replication and can be in the same or another region. Failover is not automatic for a replica; it must be promoted.

**Q3408.** A dev/test PostgreSQL server is only used during business hours. How do you reduce cost?
**A:** Use the Burstable compute tier and stop the server outside working hours. Compute is not billed while stopped, but storage still is.

**Q3409.** What is the purpose of built-in PgBouncer in PostgreSQL Flexible Server?
**A:** It pools connections so applications with many short-lived connections do not exhaust the server's connection limit. This reduces memory overhead per connection.

**Q3410.** A MySQL workload needs a managed platform with HA across zones and read replicas. Which service?
**A:** Azure Database for MySQL Flexible Server. It supports zone-redundant HA, read replicas, and the Burstable, General Purpose, and Business Critical tiers.

**Q3411.** Which Azure service is a distributed PostgreSQL option for multi-tenant or real-time analytics scale-out?
**A:** Azure Cosmos DB for PostgreSQL, powered by the Citus extension, which shards tables across nodes. Flexible Server is a single-node design and does not scale writes horizontally.

**Q3412.** What authentication method should be used for Flexible Server to avoid password management?
**A:** Microsoft Entra authentication, ideally with managed identities. It centralizes identity and supports MFA for administrators.

**Q3413.** How can you encrypt Flexible Server data with your own key?
**A:** Configure a customer-managed key in Azure Key Vault using a user-assigned managed identity. By default, data is encrypted with a service-managed key.

**Q3414.** What is the difference between geo-replication and geo-restore for relational databases?
**A:** Geo-replication keeps a continuously updated readable secondary in another region for fast failover with low RPO. Geo-restore recovers from geo-redundant backups with a longer RTO and some data loss.

**Q3415.** A DR requirement states RPO of 5 seconds and RTO of 30 seconds for a Business Critical database across regions. What do you use?
**A:** An auto-failover group using active geo-replication. Geo-restore and backups cannot meet such tight RPO and RTO.

**Q3416.** How many readable geo-secondary databases can active geo-replication create for a single Azure SQL database?
**A:** Up to four geo-secondaries. They can be in the same or different regions and can offload read workloads.

**Q3417.** What is a recommended approach to let an on-premises team run SQL Server workloads in Azure with the least change but with auto-patching and backups?
**A:** Use SQL Managed Instance if features allow it, because it keeps the SQL Server surface area with PaaS operations. Use SQL on VMs only if OS access or unsupported features are needed.

**Q3418.** What is the best way to prevent accidental deletion of a production database resource?
**A:** Apply a resource lock (CanNotDelete) on the server or resource group, plus backups with long-term retention. Azure RBAC alone does not stop an authorized delete.

## 3.5 Azure Cosmos DB Design

**Q3419.** Which Cosmos DB API should be chosen for a new application with no existing database dependencies?
**A:** The API for NoSQL, which is the native API and gets new features first. Other APIs are mainly for migrating apps written for MongoDB, Cassandra, Gremlin, or Table.

**Q3420.** A company has an existing MongoDB app and wants minimal code changes on Azure with a vCore-based, familiar pricing model. What fits?
**A:** Azure Cosmos DB for MongoDB (vCore). The RU-based flavor is better when you need elastic RU throughput and global distribution with multi-region writes.

**Q3421.** Which Cosmos DB API suits graph relationships such as social networks or recommendation traversals?
**A:** The API for Apache Gremlin. It stores vertices and edges and supports graph traversals.

**Q3422.** List the five Cosmos DB consistency levels from strongest to weakest.
**A:** Strong, bounded staleness, session, consistent prefix, and eventual. Session is the default and is the best fit for most single-user-session apps.

**Q3423.** Which consistency level guarantees linearizability?
**A:** Strong. Reads always return the latest committed write, at the cost of higher latency and reduced availability across distant regions.

**Q3424.** An app must read its own writes and see monotonic reads within a user session at the lowest cost and latency. Which level?
**A:** Session consistency. It gives read-your-writes within a session token scope without the RU cost of strong or bounded staleness.

**Q3425.** What does bounded staleness guarantee?
**A:** Reads lag behind writes by at most K versions or T time interval, after which order is guaranteed. It is the strongest option usable across regions with multi-region distribution when strong is not feasible.

**Q3426.** Why is strong consistency not available with multi-region writes?
**A:** Strong requires synchronous commit with a global quorum, which conflicts with accepting writes in multiple regions concurrently. Multi-region writes support weaker levels only.

**Q3427.** What cost impact do strong and bounded staleness reads have compared to session, consistent prefix, and eventual?
**A:** Strong and bounded staleness reads consume about twice the RUs because they need quorum reads. Weaker levels are cheaper for reads.

**Q3428.** What is a Request Unit (RU)?
**A:** A normalized measure of the CPU, memory, and IO cost of a database operation. A point read of a 1 KB item by id and partition key costs about 1 RU.

**Q3429.** What makes a good Cosmos DB partition key?
**A:** High cardinality, even distribution of storage and request volume, and presence in most queries as a filter. A bad key, like a date or a low-cardinality status, creates hot partitions.

**Q3430.** What are the limits for a logical partition in Cosmos DB?
**A:** A logical partition holds up to 20 GB of data. A key whose data may exceed that needs a different or hierarchical partition key.

**Q3431.** What are hierarchical partition keys?
**A:** They let you define up to three levels of partition key, such as tenantId, userId, sessionId, to get better distribution and avoid the 20 GB limit for large tenants. Queries that include the prefix are routed to targeted partitions.

**Q3432.** A multi-tenant app has a few huge tenants that overflow a tenantId partition key. What is the fix?
**A:** Use hierarchical partition keys such as tenantId then userId. This spreads a large tenant across multiple logical partitions while keeping tenant queries efficient.

**Q3433.** What is a cross-partition query and why avoid it?
**A:** A query that does not include the partition key, so it fans out to all physical partitions and costs more RUs. Choose a key that matches the most frequent query filter.

**Q3434.** What is the difference between provisioned throughput, autoscale, and serverless in Cosmos DB?
**A:** Provisioned has fixed RU/s billed hourly, autoscale scales between 10 percent and 100 percent of a configured maximum, and serverless bills per RU consumed with no provisioning. Serverless is single-region with a storage cap of 1 TB.

**Q3435.** A new Cosmos DB app has spiky, unpredictable traffic in a single region. Which capacity mode minimizes administration?
**A:** Autoscale provisioned throughput, which adjusts automatically within a range. Serverless suits low or occasional traffic, and manual throughput would risk throttling or overspending.

**Q3436.** A dev/test Cosmos DB account is used a few times a day in one region. Which mode minimizes cost?
**A:** Serverless, which charges only for RUs consumed and storage. Provisioned modes charge for reserved RU/s even when idle.

**Q3437.** How does autoscale billing work?
**A:** You pay each hour for the highest RU/s the system scaled to in that hour, with a minimum of 10 percent of the maximum. Autoscale costs more per RU than manual for the same steady use, so steady workloads are cheaper on manual.

**Q3438.** What happens when a Cosmos DB request exceeds the provisioned RU/s?
**A:** The request is throttled with HTTP 429 and a retry-after hint. SDKs retry automatically, but sustained throttling means you need more RU/s or a better partition key.

**Q3439.** What is the benefit of multi-region writes in Cosmos DB?
**A:** Every region accepts writes, giving low-latency writes worldwide and higher write availability at 99.999 percent SLA. The price is conflict resolution responsibility and weaker consistency options than strong.

**Q3440.** What are the conflict resolution options with multi-region writes in the NoSQL API?
**A:** Last Write Wins using the _ts property or a custom numeric path, or a custom merge stored procedure. Conflicts are rare if each region writes to different partitions.

**Q3441.** Which SLA does Cosmos DB offer for multi-region accounts with availability zones, and why add zones?
**A:** Multi-region accounts offer 99.999 percent availability for reads and, with multi-region writes, for writes. Availability zones add resilience within a region at the account level.

**Q3442.** What is the Cosmos DB change feed?
**A:** A persistent, ordered log of inserts and updates per partition that downstream consumers can process, for example with Azure Functions or the change feed processor. In the default latest version mode, deletes are not captured, so use a soft-delete flag or TTL pattern.

**Q3443.** An app must trigger downstream processing whenever an order document is created or updated in Cosmos DB. What do you use?
**A:** The change feed with an Azure Functions Cosmos DB trigger. It avoids polling and scales with partitions.

**Q3444.** What is Azure Synapse Link or Fabric mirroring for Cosmos DB used for?
**A:** It provides near real-time analytics on operational data using the analytical store or mirrored data, with no ETL and no impact on transactional RU consumption. Running analytical queries on the transactional store would compete for RUs.

**Q3445.** What is the difference between periodic and continuous backup in Cosmos DB?
**A:** Periodic takes snapshots at intervals with restore through support request. Continuous backup enables self-service point-in-time restore for 7 or 30 days.

**Q3446.** What is the integrated cache in Cosmos DB for NoSQL?
**A:** An in-memory cache inside a dedicated gateway for point reads and queries that reduces RU consumption for repeated reads. It works with eventual or session consistency.

**Q3447.** How can Cosmos DB support generative AI retrieval scenarios?
**A:** The NoSQL API supports vector indexing and vector search, allowing embeddings to be stored with the data and queried alongside it. This avoids a separate vector database for many scenarios.

**Q3448.** What is Time to Live (TTL) in Cosmos DB used for?
**A:** It automatically deletes items after a set number of seconds since last modification, at container or item level. It reduces storage cost for transient data such as sessions or telemetry.

**Q3449.** A global retail app needs single-digit millisecond reads near users in four continents and tolerates session-level consistency. What do you design?
**A:** Cosmos DB with multi-region replication to each continent, session consistency, and optionally multi-region writes. Using a single-region SQL database would add cross-continent latency.

## 3.6 Table Storage and Redis

**Q3450.** When is Azure Table storage a better choice than Cosmos DB for Table API?
**A:** When you need a simple, very low-cost key-attribute store in a single region with optional geo-redundancy. Cosmos DB Table API adds global distribution, guaranteed latency, and secondary indexes for a higher price.

**Q3451.** What query pattern is Azure Table storage optimized for?
**A:** Lookups by PartitionKey and RowKey. It has no secondary indexes and no joins, so other filters require scans.

**Q3452.** What is Azure Managed Redis?
**A:** Microsoft's newer managed Redis service built on Redis Enterprise, offering memory, balanced, compute, and flash-optimized tiers with modules such as search, JSON, and time series. It is the recommended choice over Azure Cache for Redis for new designs.

**Q3453.** An app needs an in-memory cache to reduce database load and speed up repeated reads. What pattern should be used?
**A:** Cache-aside, where the app checks Redis first and loads from the database on a miss, then populates the cache. It keeps the database as the source of truth.

**Q3454.** Which Redis feature supports geo-distributed caches with replication across regions?
**A:** Active geo-replication, available in Azure Managed Redis and in the earlier Enterprise tiers. Standard geo-replication in Premium is active-passive.

**Q3455.** How can you reduce the risk of Redis cache data loss on restart?
**A:** Enable data persistence with RDB snapshots or AOF where supported, and use zone redundancy for HA. A cache is not normally a system of record, so keep durable data in a database.

**Q3456.** How should clients authenticate to Azure Redis offerings to avoid access keys?
**A:** Use Microsoft Entra authentication with managed identities where supported, and secure network access with private endpoints. Access keys are shared secrets that need rotation.

**Q3457.** A session-state store for a web farm needs sub-millisecond reads. Cosmos DB or Redis?
**A:** Redis, because in-memory storage delivers sub-millisecond latency for simple key lookups. Cosmos DB is better for durable globally distributed data.

## 3.7 Storage Accounts and Redundancy

**Q3458.** Which storage account type is recommended for most scenarios including Blob, Files, Queues, and Tables?
**A:** Standard general-purpose v2. Premium accounts are specialized for block blobs, file shares, or page blobs with low latency.

**Q3459.** When should a Premium block blob account be used?
**A:** For workloads needing consistently low latency and high transaction rates on small objects, such as interactive analytics or IoT. It uses SSDs and supports only LRS and ZRS.

**Q3460.** What redundancy options does a Premium storage account support?
**A:** Locally redundant (LRS) and zone-redundant (ZRS) only. Geo-redundancy is not available for Premium accounts.

**Q3461.** What is the difference between LRS, ZRS, GRS, and GZRS?
**A:** LRS keeps three copies in one datacenter, ZRS spreads across three zones in a region, GRS adds an asynchronous copy to the paired region, and GZRS combines ZRS in the primary with a copy in the secondary region.

**Q3462.** What does the RA prefix mean in RA-GRS and RA-GZRS?
**A:** Read access to the secondary region endpoint at all times, not only after failover. Plain GRS and GZRS make the secondary readable only after failover.

**Q3463.** A critical app needs data to survive a zone outage and a regional disaster, and needs to read from the secondary when primary is down. What redundancy?
**A:** RA-GZRS. ZRS covers zones only, and GRS lacks zone redundancy in the primary region.

**Q3464.** The lowest-cost redundancy that still survives a datacenter failure in the region?
**A:** ZRS, because LRS stays within one datacenter. ZRS is the least expensive option with zone protection.

**Q3465.** How is data replicated to the secondary region for GRS?
**A:** Asynchronously, so there is a nonzero RPO. The last-sync-time property shows the replication lag.

**Q3466.** What is customer-managed failover for storage accounts?
**A:** It lets you initiate failover of a geo-redundant account to the secondary region, after which it becomes LRS in the new primary. Because of async replication, data written after the last sync time can be lost.

**Q3467.** How long is the durability design target for LRS, ZRS, and GRS or GZRS?
**A:** At least 11 nines for LRS, 12 nines for ZRS, and 16 nines for GRS and GZRS over a year. Higher redundancy increases durability and availability.

**Q3468.** Which services does a general-purpose v2 account host, and what is the benefit of separate accounts?
**A:** Blob, Files, Queue, and Table share a single account with shared limits and a common namespace. Separate accounts isolate performance limits, security settings, and redundancy settings per workload.

**Q3469.** What is the Azure Data Lake Storage Gen2 hierarchical namespace?
**A:** An option on a storage account that organizes blobs into real directories with atomic rename and POSIX-style ACLs. It improves performance for analytics jobs that rename or move large folders.

**Q3470.** What is the key difference between a flat Blob namespace and ADLS Gen2 when a Spark job commits output by renaming a folder?
**A:** In flat namespace, a rename copies and deletes each blob and is slow. In hierarchical namespace, rename is an atomic metadata operation.

**Q3471.** Which Blob types exist and what is each used for?
**A:** Block blobs for general objects and files, append blobs for logging, and page blobs for random-access data such as VHDs. Most workloads use block blobs.

**Q3472.** Which feature enables replicating blobs between storage accounts asynchronously, such as across regions for locality?
**A:** Object replication, which copies block blobs per rule between source and destination containers. It requires versioning and change feed.

**Q3473.** An analytics team in another region needs local read access to data stored in a single account. What is a low-effort option?
**A:** Object replication to an account in their region. RA-GRS is for DR and read access in the paired region only, not a chosen region.

## 3.8 Access Tiers, Lifecycle, and Data Protection

**Q3474.** What are the blob access tiers, and which is the default for new accounts?
**A:** Hot, cool, cold, and archive. Hot is the typical default account tier, and only hot or cool can be set as the account default.

**Q3475.** How does the cost profile differ across hot, cool, cold, and archive?
**A:** Storage cost decreases from hot to archive, while access and transaction costs increase. Archive is cheapest to store but offline and expensive to rehydrate.

**Q3476.** What are the minimum retention periods that avoid early deletion fees for cool, cold, and archive tiers?
**A:** 30 days for cool, 90 days for cold, and 180 days for archive. Deleting or moving a blob earlier incurs a prorated charge.

**Q3477.** What is special about the archive tier?
**A:** Blobs are offline and cannot be read until rehydrated to hot, cool, or cold, which takes hours. Standard priority can take up to 15 hours, and high priority can be under 1 hour for small blobs.

**Q3478.** Compliance data must be kept for 10 years, is almost never read, and may wait hours for retrieval. Which tier minimizes cost?
**A:** Archive, combined with a lifecycle policy to move it there. Cool and cold cost more for storage.

**Q3479.** What is Azure Blob lifecycle management?
**A:** A rule-based policy that moves blobs between tiers or deletes them based on age such as last modified, creation, or last access time. It automates cost optimization with no code.

**Q3480.** What must be enabled to base lifecycle rules on last access time?
**A:** Access time tracking on the storage account. Without it, only modification and creation time conditions are available.

**Q3481.** Logs older than 30 days should go to cool, older than 180 days to archive, and older than 7 years should be deleted. How do you implement this?
**A:** A lifecycle management policy with tierToCool, tierToArchive, and delete actions based on days since modification. It is the least administrative effort compared with scripts.

**Q3482.** What is blob immutable storage (WORM)?
**A:** It prevents blobs from being modified or deleted for a set interval with time-based retention policies or until a legal hold is cleared. It supports regulatory requirements like SEC 17a-4.

**Q3483.** What is the difference between a time-based retention policy and a legal hold?
**A:** A time-based policy locks data for a fixed period, while a legal hold keeps data immutable indefinitely until explicitly removed. Both can apply at container or version level.

**Q3484.** What does locking a time-based retention policy do?
**A:** A locked policy is compliant mode: the retention interval can only be extended, and blobs and the container cannot be deleted until it expires. An unlocked policy is for testing and can be changed or removed.

**Q3485.** What is the difference between blob soft delete, versioning, and snapshots?
**A:** Soft delete retains deleted data for a set period, versioning automatically keeps previous versions on every change, and snapshots are manual point-in-time copies. Together they protect against accidental deletes and overwrites.

**Q3486.** What does point-in-time restore for block blobs require?
**A:** Soft delete for blobs and containers, versioning, and change feed enabled. It restores block blobs in containers to an earlier state.

**Q3487.** How do you protect against accidental deletion of a whole storage account?
**A:** Apply a resource lock (CanNotDelete) on the account. Soft delete does not cover deleting the account itself.

## 3.9 File, Block, and Disk Storage

**Q3488.** Which Azure service provides managed SMB and NFS file shares as a fully managed PaaS for lift-and-shift of file servers?
**A:** Azure Files. It supports SMB and, on premium shares, NFS, with optional Azure File Sync to cache shares on Windows Servers.

**Q3489.** What does Azure File Sync do?
**A:** It syncs on-premises Windows file servers with Azure Files and can tier cold files to the cloud, keeping a local cache of hot files. It centralizes data in Azure while keeping local performance.

**Q3490.** What identity-based authentication options exist for Azure Files SMB shares?
**A:** On-premises AD DS, Microsoft Entra Domain Services, and Microsoft Entra Kerberos for hybrid identities. They allow NTFS-style permissions instead of the storage account key.

**Q3491.** Which Azure Files tier suits latency-sensitive workloads and which protocols does it support?
**A:** Premium file shares on SSD, which support SMB and NFS. Standard shares use HDD or pay-as-you-go tiers and support SMB and NFS 4.1 only on premium.

**Q3492.** When should Azure NetApp Files be chosen over Azure Files?
**A:** For enterprise-grade, very low-latency, high-throughput file workloads such as SAP HANA, HPC, and databases, with service levels, cross-region replication, and dual-protocol access. It is more costly and needs a delegated subnet.

**Q3493.** What service levels does Azure NetApp Files offer?
**A:** Standard, Premium, and Ultra, with a flexible option that decouples capacity and throughput. They define throughput per TiB of provisioned capacity.

**Q3494.** A Linux HPC cluster needs POSIX NFS shared storage with high throughput. Which options are candidates and which is the strongest?
**A:** Azure NetApp Files is the strongest for performance and POSIX behavior, and Azure Files premium NFS or Blob NFS 3.0 are cheaper. Choose NetApp when latency and throughput are decisive.

**Q3495.** What is Blob NFS 3.0 support best used for?
**A:** Large-scale read-heavy workloads, such as HPC and analytics, that need NFS access to blob data. It requires hierarchical namespace and is not a general file server replacement.

**Q3496.** Why would an architect choose Azure Elastic SAN?
**A:** To consolidate block storage for many workloads into a SAN-like resource with pooled capacity and performance, iSCSI access, and private endpoints. It is suited for VMs, containers, and Azure VMware Solution when managing many individual disks is cumbersome.

**Q3497.** What protocol do Elastic SAN volumes use to connect to clients?
**A:** iSCSI. Volumes can be reached from VMs, AKS, and Azure VMware Solution through a virtual network.

**Q3498.** List the managed disk types from lowest to highest performance.
**A:** Standard HDD, Standard SSD, Premium SSD, Premium SSD v2, and Ultra Disk. Choose the cheapest that meets IOPS and latency needs.

**Q3499.** What is the main advantage of Premium SSD v2 over Premium SSD?
**A:** You can set capacity, IOPS, and throughput independently and change them without resizing, so you pay only for performance needed. It is zonal and has restrictions such as no host caching.

**Q3500.** A SQL Server VM needs sub-millisecond latency and over 100,000 IOPS on a single disk with adjustable performance. Which disk type?
**A:** Ultra Disk, which offers the highest IOPS and throughput with the lowest latency. Premium SSD v2 is also a candidate for high performance at lower cost if its limits fit.

**Q3501.** Which disk configuration supports Windows Server failover clustering on Azure VMs with shared storage?
**A:** Azure shared disks on Premium SSD, Ultra, or Standard SSD attached to multiple VMs. Ordinary managed disks attach to a single VM.

**Q3502.** How can managed disks be made resilient to a zone failure?
**A:** Use ZRS disks (Premium SSD and Standard SSD) so data is synchronously replicated across zones. LRS disks live in a single zone.

**Q3503.** What are the encryption options for Azure managed disks?
**A:** Server-side encryption with platform-managed keys by default, customer-managed keys via a disk encryption set, encryption at host, and Azure Disk Encryption using BitLocker or dm-crypt. Encryption at host also covers temp disks and caches.

**Q3504.** What is an ephemeral OS disk and when is it useful?
**A:** An OS disk stored on local VM storage with no persistence, giving lower latency and no disk cost. It suits stateless workloads and scale sets that can be reimaged.

**Q3505.** A fleet of stateless VMs needs fast reimaging and the lowest OS disk cost. What do you recommend?
**A:** Ephemeral OS disks, because they are free of managed disk charges and reimage quickly. Premium SSD OS disks persist data that is unnecessary here.

**Q3506.** How do you back up Azure managed disks and VMs centrally?
**A:** Use Azure Backup with a backup vault policy for disks or a Recovery Services vault for VMs. Snapshots alone are manual and lack policy-based retention.

## 3.10 Storage Security and Access

**Q3507.** What are the three kinds of shared access signatures?
**A:** User delegation SAS signed with Microsoft Entra credentials, service SAS signed with the account key for one service, and account SAS signed with the account key across services. User delegation is the most secure and applies to Blob and ADLS Gen2.

**Q3508.** Which authorization method is recommended for apps accessing Blob storage?
**A:** Microsoft Entra ID with Azure RBAC and managed identities, for example Storage Blob Data Contributor. Shared Key gives full account access and cannot be scoped.

**Q3509.** How do you prevent clients from using the account keys?
**A:** Disable shared key authorization on the storage account so only Entra ID and user delegation SAS work. This forces identity-based access.

**Q3510.** How do you revoke a service SAS before expiry without rotating the account key?
**A:** Associate it with a stored access policy and delete or modify the policy. A SAS with ad hoc parameters can only be revoked by rotating the key.

**Q3511.** A partner must upload files for 24 hours with no Azure identity and only to one container. What do you give them?
**A:** A short-lived SAS scoped to the container with write permission, ideally a user delegation SAS with HTTPS-only. Handing out the account key would expose everything.

**Q3512.** What is the difference between a service endpoint and a private endpoint for Storage?
**A:** A service endpoint keeps the public IP but restricts traffic to your VNet over the Azure backbone. A private endpoint gives the storage account a private IP in your VNet and supports on-premises access through VPN or ExpressRoute.

**Q3513.** A storage account must be reachable only from on-premises over ExpressRoute and from a VNet, with no public exposure. What do you configure?
**A:** A private endpoint for the needed sub-resource, private DNS zone resolution, and public network access disabled. Service endpoints cannot be used from on-premises.

**Q3514.** Why do you create separate private endpoints for blob and dfs on an ADLS Gen2 account?
**A:** Each storage sub-resource has its own endpoint and private DNS zone. An app using the ABFS driver calls the dfs endpoint, not blob.

**Q3515.** How can a trusted Azure service such as Azure Backup access a firewall-protected storage account?
**A:** Enable the exception to allow trusted Microsoft services or use resource instance rules. Without it, the firewall blocks them.

**Q3516.** What encryption is applied to data in Azure Storage by default?
**A:** 256-bit AES server-side encryption with Microsoft-managed keys, always on. You can switch to customer-managed keys in Key Vault or Managed HSM.

**Q3517.** What is infrastructure encryption in Azure Storage?
**A:** An optional second layer of encryption with a different key and algorithm at the infrastructure level, giving double encryption. It must be enabled when the account is created.

**Q3518.** What is an encryption scope?
**A:** It allows different keys, Microsoft or customer managed, to encrypt data at the container or blob level in one account. It supports multitenant isolation of keys.

**Q3519.** How do you disallow anonymous public read access to blobs across an organization?
**A:** Set AllowBlobPublicAccess to false on storage accounts, enforced with Azure Policy. Setting container ACLs individually is error-prone.

**Q3520.** What does Microsoft Defender for Storage provide?
**A:** Threat detection for anomalous access, plus malware scanning on upload and sensitive data discovery for Blob storage. It adds protection against compromised keys and malicious uploads.

**Q3521.** How do you ensure all traffic to storage uses encryption in transit?
**A:** Enable secure transfer required and set a minimum TLS version. Unencrypted HTTP requests are then rejected.

**Q3522.** On ADLS Gen2, how do you give a data scientist access to only one folder?
**A:** Use POSIX ACLs on the directory combined with an Azure RBAC role where needed, preferably assigned to a Microsoft Entra group. RBAC at container scope would expose more data than necessary.

## 3.11 Moving Data to Azure

**Q3523.** Which tool copies data to and from Blob and Files over the network using a command line, with high throughput and resume?
**A:** AzCopy. It supports SAS and Entra auth, parallelism, and scheduling via scripts.

**Q3524.** What is Azure Storage Mover?
**A:** A managed migration service for moving on-premises SMB and NFS file shares to Azure Blob or Azure Files using agents orchestrated centrally. It simplifies large-scale file migrations instead of scripting separate copies.

**Q3525.** A company must move 500 TB from a datacenter with a 100 Mbps link. What do you use?
**A:** Azure Data Box, an offline physical device shipped to Azure for upload. Online transfer would take many months.

**Q3526.** Which Data Box family member fits a tens-of-terabytes transfer using a rugged appliance versus petabyte scale?
**A:** Data Box (about 80 TB usable) for tens of terabytes, and Data Box Heavy for hundreds of terabytes up to roughly a petabyte. Data Box Disk covers smaller data sets in disks.

**Q3527.** What is Data Box Gateway?
**A:** A virtual appliance on-premises that transfers data to Azure Storage over the network, acting as a cache. It is for ongoing ingestion, unlike the physical Data Box.

**Q3528.** What is the Azure Import/Export service used for?
**A:** Shipping your own disk drives to an Azure datacenter to import to or export from Blob or Files. Data Box is preferred when Microsoft-provided devices are acceptable.

**Q3529.** A company wants to continuously replicate on-premises Windows file servers to Azure and keep local caching. Which service?
**A:** Azure File Sync with Azure Files. AzCopy is a one-time or scripted copy without a cache.

**Q3530.** Which service orchestrates scheduled batch copy of data from on-premises SQL Server and SaaS sources into a data lake?
**A:** Azure Data Factory or Data Factory in Fabric with a self-hosted integration runtime for on-premises sources. AzCopy handles files, not database sources.

**Q3531.** What is a self-hosted integration runtime and why use it?
**A:** A Data Factory compute agent installed on-premises or in a private network to reach data sources not exposed publicly. Without it, ADF cannot connect to private sources.

**Q3532.** How do you migrate an on-premises SQL Server database with minimal downtime to Azure SQL?
**A:** Use Azure Database Migration Service in online mode, or the Managed Instance link for MI. Offline backup/restore causes longer outage.
