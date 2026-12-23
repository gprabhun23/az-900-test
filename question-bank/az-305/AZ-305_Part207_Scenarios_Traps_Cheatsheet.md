# AZ-305 Part 207 — Scenarios, Traps and Cheatsheet

**Covers:** Cross-domain review: true/false traps, pick-the-right-service one-liners, Well-Architected trade-offs, mixed-domain case scenarios, numbers worth remembering, and recently changed or retired services.

---

## 7.1 True/False Traps Across All Domains

**Q3982.** True or false: Azure Policy can grant a user permission to create resources.
**A:** False. Policy only denies, audits, modifies or deploys to enforce compliance; RBAC grants access. A request needs RBAC to allow it and Policy not to deny it.

**Q3983.** True or false: A user with the Contributor role can assign roles to other users.
**A:** False. Contributor cannot write role assignments; you need Owner, User Access Administrator or Role Based Access Control Administrator.

**Q3984.** True or false: A Policy assignment with the Deny effect deletes resources that already violate it.
**A:** False. Deny only blocks new or updated resources; existing ones are just flagged noncompliant. Fix them with a remediation task using Modify or DeployIfNotExists, or by hand.

**Q3985.** True or false: A CanNotDelete resource lock can be bypassed by a subscription Owner without removing the lock.
**A:** False. Locks apply to all roles including Owner; the lock must be removed first (which needs lock-management permission). Locks are a guardrail against accidents, not a permission system.

**Q3986.** True or false: A policy assigned at a management group applies to all child subscriptions and resource groups.
**A:** True. Assignments inherit downward through the hierarchy unless an exclusion (notScopes) is set, so assign at the highest sensible scope.

**Q3987.** True or false: A managed identity requires you to rotate its secret every 90 days.
**A:** False. Azure manages and rotates the credentials for you, which is why managed identities beat service principals with secrets for Azure-hosted workloads.

**Q3988.** True or false: Conditional Access is evaluated before the user completes first-factor authentication.
**A:** False. Conditional Access policies are enforced after first-factor authentication succeeds, so it is a policy decision point, not a first line of defense.

**Q3989.** True or false: Privileged Identity Management needs Microsoft Entra ID P2 (or Governance) licensing.
**A:** True. Just-in-time, time-bound and approval-based role activation is a P2 feature, so factor licensing into a design that uses PIM.

**Q3990.** True or false: Azure AD B2C (External ID for customers) and B2B guest access solve the same problem.
**A:** False. B2B invites partner or guest workforce users into your workforce tenant; the customer identity product (B2C, now External ID) serves consumers signing up to your apps.

**Q3991.** True or false: Service endpoints give a PaaS resource a private IP address inside your VNet.
**A:** False. Service endpoints keep the public IP and just restrict access to your subnet over the backbone; Private Endpoints (Private Link) assign a private IP from your VNet.

**Q3992.** True or false: NSGs are stateful, so return traffic for an allowed inbound flow needs no extra rule.
**A:** True. NSG rules are stateful: if you allow the flow in one direction, the reply is allowed automatically.

**Q3993.** True or false: An NSG can allow or deny traffic by FQDN such as *.contoso.com.
**A:** False. NSGs filter on IP, port, protocol, service tags and ASGs. FQDN filtering needs Azure Firewall application rules (or an NVA).

**Q3994.** True or false: VNet peering is transitive, so spoke A can reach spoke B through the hub automatically.
**A:** False. Peering is non-transitive; you need a firewall or NVA in the hub with user-defined routes, a gateway transit pattern, or Virtual WAN.

**Q3995.** True or false: The secondary region of a GRS storage account can be read at any time.
**A:** False. GRS secondary is not readable until failover; you need RA-GRS or RA-GZRS for read access to the secondary endpoint.

**Q3996.** True or false: LRS keeps your data available through a single availability zone outage.
**A:** False. LRS keeps three copies inside a single datacenter, so a datacenter or zone-level event can take it down; use ZRS or GZRS for zone resilience.

**Q3997.** True or false: Cosmos DB Strong consistency can be used on accounts with multiple write regions.
**A:** False. Strong consistency is not supported with multi-region writes; pick Bounded Staleness or weaker, or use a single write region.

**Q3998.** True or false: Azure SQL Database active geo-replication fails over automatically without any configuration.
**A:** False. Active geo-replication failover is manual. Auto-failover groups add automatic failover policy and stable read-write and read-only listener endpoints.

**Q3999.** True or false: Azure Site Recovery replaces the need for Azure Backup.
**A:** False. Site Recovery replicates workloads for region-level DR and failover; Backup provides retention and point-in-time recovery from corruption, deletion or ransomware.

**Q4000.** True or false: Availability zones protect an application from a full regional outage.
**A:** False. Zones protect against datacenter-level failure within a region; regional outages require a second region (paired or otherwise) and a failover design.

**Q4001.** True or false: Azure Traffic Manager proxies and inspects HTTP traffic like a reverse proxy.
**A:** False. Traffic Manager is DNS-based routing only; the client connects directly to the chosen endpoint. Front Door is the proxying, WAF-capable global option.

**Q4002.** True or false: In App Service, each app inside a plan can be scaled out independently of the plan.
**A:** False. Scale is a property of the App Service plan, so all apps in that plan share the same instance count (unless using per-app scaling in supported tiers).

**Q4003.** True or false: An Azure savings plan for compute locks you to a specific VM size and region.
**A:** False. Savings plans are a flexible hourly commitment across VM families, sizes and regions (and some other compute services); reservations are the size-and-scope-specific option.

**Q4004.** True or false: Spot VMs are a good fit for a stateful production database.
**A:** False. Spot VMs can be evicted at any time with short notice, so use them for interruptible work such as batch, CI agents or stateless workers.

**Q4005.** True or false: Service Bus topics and queues deliver messages in FIFO order by default.
**A:** False. Ordering needs message sessions (session ID), which also give you ordered processing per session; otherwise competing consumers may process out of order.

**Q4006.** True or false: Password hash synchronization sends users' actual passwords to the cloud.
**A:** False. Entra Connect synchronizes a hash of a hash of the password, never the plaintext or the on-premises hash itself.

---

## 7.2 Pick the Right Service

**Q4007.** Global HTTP/S entry point with WAF, TLS offload, caching and fast failover across regions?
**A:** Azure Front Door. It is a global Layer 7 proxy; Traffic Manager is only DNS, and Application Gateway is regional.

**Q4008.** Route clients across regions using DNS, for any protocol, with health probes?
**A:** Azure Traffic Manager. It returns the best endpoint by DNS and does not sit in the data path.

**Q4009.** Regional Layer 7 load balancer with path-based routing, WAF and autoscale inside a VNet?
**A:** Application Gateway v2 with WAF. Use it for regional HTTP/S; pair with Front Door for global.

**Q4010.** Regional Layer 4 TCP/UDP load balancing with zone redundancy?
**A:** Azure Load Balancer Standard. It is the L4 option; Basic SKU is retired.

**Q4011.** Private, non-internet, predictable-latency connection from on-premises to Azure?
**A:** ExpressRoute. VPN Gateway is encrypted but runs over the public internet.

**Q4012.** Connect many branches and VNets with automated any-to-any transit and optional secured hubs?
**A:** Azure Virtual WAN. It replaces hand-built hub-and-spoke routing at scale.

**Q4013.** Central egress control with FQDN filtering, threat intelligence and network rules?
**A:** Azure Firewall (Premium adds TLS inspection and IDPS). NSGs cannot filter by FQDN.

**Q4014.** Access an Azure PaaS service over a private IP in your VNet and block public access?
**A:** Private Link with a Private Endpoint plus private DNS zones. Service endpoints do not give a private IP.

**Q4015.** RDP or SSH to VMs with no public IPs and no open management ports?
**A:** Azure Bastion. It brokers sessions over TLS from the portal or native client.

**Q4016.** Workforce sign-in with SSO to thousands of SaaS apps?
**A:** Microsoft Entra ID enterprise applications (SAML, OIDC, SCIM provisioning).

**Q4017.** Consumers sign up and sign in with social accounts to a public app?
**A:** Microsoft Entra External ID (the successor to Azure AD B2C for new customers), the customer identity option.

**Q4018.** Admins need just-in-time, approved, time-limited elevation to roles?
**A:** Privileged Identity Management (PIM). Add access reviews to prove ongoing need.

**Q4019.** Recurring recertification of group and app access, plus access packages for onboarding?
**A:** Entra ID Governance: access reviews and entitlement management.

**Q4020.** Lift-and-shift apps need LDAP, Kerberos and domain join without running domain controllers?
**A:** Microsoft Entra Domain Services, a managed domain. If you need full AD control, run AD DS on VMs instead.

**Q4021.** Azure-hosted app must call Azure services with no secrets in code or config?
**A:** Managed identity (system-assigned or user-assigned) with RBAC. User-assigned is better when shared across resources.

**Q4022.** Block or step up sign-ins based on user or sign-in risk?
**A:** Entra ID Protection signals consumed by Conditional Access (needs P2).

**Q4023.** Store secrets, keys and certificates with soft delete and purge protection?
**A:** Azure Key Vault; choose Managed HSM when you need single-tenant, customer-controlled HSM at FIPS 140 Level 3.

**Q4024.** Globally distributed, multi-region writes, single-digit-millisecond NoSQL?
**A:** Azure Cosmos DB with multi-region writes and a consistency level weaker than Strong.

**Q4025.** Near-100% SQL Server compatibility (SQL Agent, cross-database queries, native VNet) as PaaS?
**A:** Azure SQL Managed Instance. Azure SQL Database is the choice when you do not need instance-level features.

**Q4026.** Many databases with unpredictable, varying load and a shared budget, as in SaaS tenants?
**A:** Azure SQL elastic pools, which share DTU or vCore resources across databases.

**Q4027.** Ingest millions of telemetry events per second with consumer groups and replay?
**A:** Azure Event Hubs. Add Capture for landing data to Blob or ADLS.

**Q4028.** React to discrete events (blob created, resource changed) and fan out to handlers?
**A:** Azure Event Grid, push-based routing for discrete events, not a durable high-volume stream.

**Q4029.** Enterprise messaging with queues, topics, dead-lettering, sessions and transactions?
**A:** Azure Service Bus. Storage Queues are the simple, cheap, large-backlog alternative.

**Q4030.** Fast ad hoc analytics over time-series and log telemetry?
**A:** Azure Data Explorer (Kusto), which also powers Log Analytics queries.

**Q4031.** Orchestrate and schedule ETL and ELT across many sources with no servers to manage?
**A:** Azure Data Factory (or Fabric Data Factory pipelines).

**Q4032.** Replicate Azure VMs to another region and run recovery plans?
**A:** Azure Site Recovery. Backup is for retention, not failover.

**Q4033.** Migrate VMware workloads with no re-platforming and keep VMware tooling?
**A:** Azure VMware Solution. Use Azure Migrate for discovery, assessment and migration of VMs to native Azure VMs.

**Q4034.** Run containerized microservices with scale to zero, KEDA and Dapr, without managing Kubernetes?
**A:** Azure Container Apps. Choose AKS when you need full Kubernetes control.

**Q4035.** Short-lived event-driven code with consumption billing?
**A:** Azure Functions (Consumption or Flex Consumption plan). Use Durable Functions for stateful workflows.

**Q4036.** Large-scale parallel or HPC jobs with pooled compute nodes and low-priority options?
**A:** Azure Batch, which schedules jobs across managed VM pools.

**Q4037.** Enforce naming, allowed regions and required tags across subscriptions?
**A:** Azure Policy at management group scope, using initiatives and remediation.

**Q4038.** Repeatable, versioned infrastructure as code that is native to Azure?
**A:** Bicep (compiles to ARM), with template specs and deployment stacks for sharing and lifecycle control.

**Q4039.** Cloud-native SIEM and SOAR across Azure, Microsoft 365 and other clouds?
**A:** Microsoft Sentinel, built on a Log Analytics workspace. Defender for Cloud covers posture and workload protection.

---

## 7.3 Well-Architected Framework and Architecture Patterns

**Q4040.** Name the five pillars of the Azure Well-Architected Framework.
**A:** Reliability, Security, Cost Optimization, Operational Excellence and Performance Efficiency. Every design decision trades between them.

**Q4041.** Reliability versus cost: how do you decide between active-active and active-passive multi-region?
**A:** Let the workload's RTO, RPO and SLO decide. Active-active gives the fastest recovery but roughly doubles running cost and adds data-consistency complexity; active-passive (warm or cold standby) is cheaper but recovers slower.

**Q4042.** Security versus performance: where does adding inspection hurt, and how do you mitigate?
**A:** Firewall TLS inspection, WAF and forced tunneling add latency and cost. Scope inspection to high-risk flows, use Private Link and caching at the edge, and size the SKUs for the throughput you need.

**Q4043.** What does the Well-Architected "design for failure" principle mean in practice?
**A:** Assume components will fail: use zones, retries with backoff, health probes, timeouts and graceful degradation. Test it with fault injection, for example Azure Chaos Studio.

**Q4044.** Which Azure Architecture Center pattern stops a failing dependency from being hammered by retries?
**A:** Circuit Breaker, usually combined with Retry and exponential backoff. It fails fast and lets the dependency recover.

**Q4045.** Which pattern isolates resources so a fault in one component does not take down the others?
**A:** Bulkhead. Examples are separate thread pools, separate node pools or separate scale units.

**Q4046.** Which pattern leverages queues to absorb spikes so the backend processes at its own pace?
**A:** Queue-Based Load Leveling. A Service Bus or Storage queue buffers bursts and protects the consumer.

**Q4047.** Which pattern lets many workers pull from one queue to scale processing?
**A:** Competing Consumers. Add instances to drain the queue faster, and design handlers to be idempotent.

**Q4048.** Which pattern replaces a legacy system gradually by routing features to new services?
**A:** Strangler Fig. A facade routes requests to the old or new implementation until the legacy app can be retired.

**Q4049.** Which pattern avoids dual-write inconsistency between a database and a message broker?
**A:** Transactional Outbox: write the event to an outbox table in the same transaction, then publish it asynchronously.

**Q4050.** Which pattern separates read and write models so each can scale and be optimized independently?
**A:** CQRS, often paired with Event Sourcing. Be aware it adds eventual consistency and complexity, so use it only where the load profile justifies it.

**Q4051.** Which pattern deploys a stamp of the full application per region or tenant group to scale out?
**A:** Deployment Stamps (scale units). It is a natural fit for multitenant SaaS and mission-critical designs.

**Q4052.** Which pattern lets you validate a new version on a small share of traffic before full rollout?
**A:** Canary releasing (and blue-green for fast switch and rollback). Use deployment slots, Front Door weights or AKS ingress splitting.

**Q4053.** Which pattern moves cross-cutting features such as proxy, logging or mTLS next to the app without changing it?
**A:** Sidecar (and Ambassador for outbound proxying). Service meshes use it extensively.

**Q4054.** Operational Excellence: what is the preferred way to change production infrastructure?
**A:** Declarative infrastructure as code through CI/CD with review, safe deployment practices and rollback. Avoid manual portal changes that cause drift.

**Q4055.** Cost Optimization: name three high-impact, low-risk levers.
**A:** Right-size and auto-scale, use reservations or savings plans for steady baseline, and use Hybrid Benefit. Also shut down or deallocate dev/test and tier cold data.

**Q4056.** Performance Efficiency: when should you scale up versus scale out?
**A:** Scale out for stateless tiers (cheaper increments, better resilience); scale up when the workload cannot be partitioned, such as a single-writer database. Use autoscale to match demand.

**Q4057.** What is the difference between a workload's SLO, SLA and RTO?
**A:** An SLO is your internal reliability target, an SLA is the contractual commitment (Microsoft's to you, or yours to customers), and RTO is how long recovery is allowed to take after an outage. RPO is the tolerated data loss window.

---

## 7.4 Mixed-Domain Case Scenarios

**Q4058.** Contoso must lift and shift 200 on-premises Windows and Linux VMs to Azure with minimal change, and needs DR to a second region with an RTO of 4 hours. What do you recommend?
**A:** Use Azure Migrate for discovery, assessment and migration, land VMs in zone-aware landing zones, and protect them with Azure Site Recovery replication to the paired or secondary region with recovery plans, plus Azure Backup for retention. Avoid re-platforming everything first, and do not treat Backup alone as DR because restoring large VMs into a new region will likely miss a 4-hour RTO.

**Q4059.** A retailer runs a customer web app that must survive a regional outage with minimal downtime and has users on three continents. What is the best design?
**A:** Deploy stamps in at least two regions behind Azure Front Door with WAF, use zone-redundant App Service or AKS in each region, and use a globally replicated data tier such as Cosmos DB multi-region or SQL auto-failover groups. Avoid Traffic Manager alone when you need WAF, caching and fast failover at Layer 7, and avoid a single-region design with only availability zones.

**Q4060.** A bank has 20,000 employees in on-premises AD and wants SSO to Microsoft 365 and Azure apps, MFA, and continued sign-in if the internet link to the cloud is down. What do you design?
**A:** Use Entra Connect with password hash synchronization (optionally plus seamless SSO) and Conditional Access with MFA; PHS also works as a fallback if you keep federation. Avoid AD FS-only federation as the sole path because its on-premises farm is an availability and operational burden.

**Q4061.** A healthcare provider must store patient records so only the application can read them, keys must be customer-controlled, and the data cannot cross EU borders. What fits?
**A:** Use Azure SQL or Cosmos DB in an EU region with Policy restricting allowed locations, customer-managed keys in Key Vault or Managed HSM, Always Encrypted for sensitive columns, Private Link and managed identity for access. Avoid geo-redundancy that pairs to a region outside the EU, and avoid shared access keys.

**Q4062.** A logistics firm ingests 500,000 events per second from trucks, needs near-real-time anomaly alerts and cheap long-term storage for analytics. What architecture?
**A:** Ingest with Event Hubs (Capture to ADLS Gen2), process streams with Stream Analytics or Spark in Fabric or Databricks for alerts, and query history with Synapse or Fabric. Avoid Service Bus or Event Grid for this volume because they are not built for high-throughput telemetry streams.

**Q4063.** A manufacturer has 50,000 IoT devices that send telemetry and receive cloud-to-device commands, with per-device identity and firmware updates. What is the ingestion design?
**A:** Use Azure IoT Hub with the Device Provisioning Service for zero-touch enrollment and per-device identities, route telemetry to Event Hubs or storage, and analyze in Azure Data Explorer or Stream Analytics. Avoid plain Event Hubs for this because it lacks device identity, twins and cloud-to-device messaging.

**Q4064.** A SaaS startup wants to host hundreds of tenants with strong data isolation but low per-tenant cost, and a few large tenants need dedicated resources. What do you recommend?
**A:** Use a hybrid tenancy model: pool small tenants in elastic pools (or shared schemas) and use deployment stamps for large tenants with dedicated databases or stamps, with a tenant catalog and per-tenant identity via Entra External ID. Avoid one subscription per tenant at this scale and avoid a fully shared database if isolation is a contractual requirement.

**Q4065.** A company spends too much on dev and test VMs that run only during business hours, and production has steady 24x7 load. What cost plan?
**A:** Auto-shutdown or schedule start/stop for non-production, use dev/test pricing, and cover the steady production baseline with reservations or a savings plan plus Hybrid Benefit. Avoid buying reservations for variable or short-lived workloads.

**Q4066.** A government agency needs administrators to manage 40 subscriptions with least privilege and auditability, and policy must be uniform. What governance model?
**A:** Build a management group hierarchy (landing zone model), assign Azure Policy initiatives and RBAC at management group scope, use PIM for eligible admin roles, and send activity logs to a central Log Analytics workspace. Avoid per-subscription ad hoc owners and permanent standing admin access.

**Q4067.** An on-premises app needs 1 Gbps of steady, private, low-latency connectivity to Azure, with resilience if the carrier path fails. What network design?
**A:** Provision a zone-redundant ExpressRoute gateway with a circuit at the needed bandwidth, ideally two circuits in different peering locations, with site-to-site VPN as a backup path. Avoid relying on VPN alone for latency and throughput commitments, and avoid a single circuit as the only path to a critical workload.

**Q4068.** A media company serves large video files globally and wants to reduce origin load and cost. What do you use?
**A:** Store videos in Blob Storage and cache at the edge with Azure Front Door (or Azure CDN offerings that are not retired), using lifecycle rules to move old content to cool or cold tiers. Avoid streaming everything from a single-region origin, and do not use Azure CDN classic products that are retiring.

**Q4069.** A company wants to process uploaded invoices as they arrive, extract data, and store results, with spiky volume and minimal operations. What is the design?
**A:** Upload to Blob Storage, use an Event Grid subscription to trigger Azure Functions that call Document Intelligence and write results to Cosmos DB or SQL, with a queue for retries and poison handling. Avoid polling the container on a timer and avoid always-on VMs for sporadic work.

**Q4070.** A fintech's AKS microservices need secrets with no credentials in code and must reach Azure SQL privately. What do you set up?
**A:** Use workload identity (managed identity federation) with Key Vault via the CSI driver or direct calls, Microsoft Entra authentication to Azure SQL, and a Private Endpoint with private DNS. Avoid storing connection strings in Kubernetes secrets and avoid public endpoints with IP allow lists.

**Q4071.** A company must keep audit logs for 7 years at lowest cost while keeping the last 90 days queryable. What do you configure?
**A:** Send logs to a Log Analytics workspace with 90 days interactive retention plus long-term retention (archive) up to 12 years, or export to immutable Blob storage with a time-based retention policy and lifecycle to archive tier. Avoid keeping all 7 years in the interactive tier, which is expensive.

**Q4072.** A company needs to protect backups from being deleted by a compromised admin account. What do you recommend?
**A:** Use a Recovery Services vault with soft delete, multi-user authorization (Resource Guard) and immutable vault settings, and separate the guard owner from backup admins. Avoid relying on RBAC alone because a compromised owner can still disable protection.

**Q4073.** A SQL Server 2016 on-premises database with SQL Agent jobs and cross-database queries must move to Azure with minimal code change and no VM management. What target?
**A:** Azure SQL Managed Instance, migrated with Azure Database Migration Service or Managed Instance link for near-zero downtime. Avoid Azure SQL Database single database because it lacks SQL Agent and cross-database queries in the same way, and avoid SQL on VM unless you need OS access.

**Q4074.** A global game needs a leaderboard with single-digit-millisecond reads worldwide and tolerates slightly stale scores. What data tier?
**A:** Cosmos DB with multi-region replication and Session or Eventual consistency, plus Azure Managed Redis if hot read caching is needed. Avoid Strong consistency because it adds cross-region latency and is unnecessary here.

**Q4075.** A company wants all developer-created storage accounts to use private endpoints and HTTPS only, and be fixed automatically if someone deviates. How?
**A:** Assign Azure Policy initiative with Deny for public network access and DeployIfNotExists or Modify for secure transfer, with remediation tasks and managed identity for the assignment. Avoid relying on code review alone, and remember Deny cannot fix existing resources.

**Q4076.** A partner portal must let external vendor staff sign in with their own corporate identities and get access to a few apps for 90 days. What identity design?
**A:** Use Entra B2B collaboration with entitlement management access packages that expire after 90 days and access reviews, plus Conditional Access for guests. Avoid creating local accounts for vendors, and avoid the customer identity product for workforce partners.

**Q4077.** An e-commerce site has predictable daily peaks and occasional flash sales ten times larger. How do you design compute for cost and reliability?
**A:** Use App Service or AKS with autoscale rules (and scheduled scaling for known peaks), keep a reserved baseline, cache with Azure Managed Redis, and buffer orders through a queue. Avoid provisioning for peak all day and avoid scale-up-only designs that cannot absorb a 10x spike.

---

## 7.5 Limits, SLAs and Numbers Worth Remembering

**Q4078.** How do you calculate the composite SLA of components in series, and what is 99.95% in series with 99.99%?
**A:** Multiply the SLAs: 0.9995 x 0.9999 is about 99.94%. A chain is always less available than its weakest link.

**Q4079.** How do you calculate availability of two redundant, independent components in parallel, each 99.9%?
**A:** 1 minus (0.001 x 0.001) = 99.9999%. Redundancy multiplies the failure probabilities, but only if the failures are truly independent.

**Q4080.** Roughly how much downtime per year do 99.9%, 99.95%, 99.99% and 99.999% allow?
**A:** About 8.8 hours, 4.4 hours, 52 minutes and 5 minutes. Each extra nine cuts allowed downtime by a factor of ten.

**Q4081.** What are the VM SLA tiers for a single VM with premium SSD, an availability set, and availability zones?
**A:** 99.9%, 99.95% and 99.99% respectively. Zones also protect against datacenter-level failure, availability sets only against rack and host maintenance.

**Q4082.** How many copies and how many nines of durability does LRS provide?
**A:** Three copies in one datacenter, at least 11 nines (99.999999999%) of durability over a year.

**Q4083.** How many copies and how many nines does ZRS provide?
**A:** Three copies across three availability zones in one region, at least 12 nines of durability.

**Q4084.** How many copies and how many nines does GRS or GZRS provide?
**A:** Six copies (three in the primary, three in the secondary region) and at least 16 nines of durability. GZRS uses ZRS in the primary and LRS in the secondary.

**Q4085.** What is the order of Cosmos DB consistency levels from strongest to weakest?
**A:** Strong, Bounded Staleness, Session, Consistent Prefix, Eventual. Session is the default and the most common choice.

**Q4086.** What are the access tiers' minimum retention periods for Blob storage cool, cold and archive?
**A:** 30 days for cool, 90 days for cold and 180 days for archive; early deletion incurs a charge. Archive data must be rehydrated (takes hours) before reading.

**Q4087.** How many IP addresses does Azure reserve in each subnet, and what is the smallest supported subnet?
**A:** Five reserved addresses per subnet; the smallest subnet is /29 (the largest is /2 for a VNet range).

**Q4088.** What name and size guidance applies to the VPN or ExpressRoute gateway subnet?
**A:** It must be named GatewaySubnet, and /27 or larger is recommended so it can grow and support coexistence and active-active designs.

**Q4089.** What VPN types and client protocols should you remember for VPN Gateway?
**A:** Site-to-site and VNet-to-VNet use IPsec/IKE tunnels; point-to-site supports OpenVPN, SSTP and IKEv2. Use route-based VPN for most modern scenarios.

**Q4090.** What ExpressRoute basics should you remember about redundancy and SKUs?
**A:** Each circuit has two connections to Microsoft edge routers for redundancy, but a single peering location is still a single point of failure. Local, Standard and Premium SKUs differ in reach, and Premium extends connectivity globally.

**Q4091.** What is the maximum depth of the management group hierarchy?
**A:** Six levels, not counting the tenant root group or the subscription level.

**Q4092.** How many role assignments can you have per subscription?
**A:** 4,000. Assign roles to groups instead of individuals to avoid hitting limits.

**Q4093.** How often are crash-consistent recovery points created by Azure Site Recovery for Azure VMs?
**A:** Every 5 minutes. App-consistent snapshots are taken less often on a schedule you configure.

**Q4094.** What are the availability set fault domain and update domain maximums?
**A:** Up to 3 fault domains and up to 20 update domains. Fault domains are rack-level, update domains are planned-maintenance batches.

**Q4095.** What is the maximum retention on Event Hubs?
**A:** Up to 7 days on Standard, and up to 90 days on Premium and Dedicated. For long retention, use Capture to Blob or ADLS.

**Q4096.** What are the message size limits for Storage Queues versus Service Bus?
**A:** Storage Queue messages are up to 64 KB; Service Bus is 256 KB on Standard and up to 100 MB on Premium. Larger payloads go in Blob storage with a reference in the message.

**Q4097.** What is the default and maximum execution timeout of Azure Functions on the Consumption plan?
**A:** Five minutes default and ten minutes maximum. Use Durable Functions, Premium or Flex Consumption, or a different service for longer work.

**Q4098.** What is the Key Vault soft-delete retention range and what extra setting blocks early purge?
**A:** 7 to 90 days. Purge protection prevents anyone, including admins, from purging a deleted vault or object before the period ends.

**Q4099.** Is VNet peering supported across regions and across subscriptions?
**A:** Yes to both. Global VNet peering works across regions, but address spaces must not overlap and peering is non-transitive.

**Q4100.** What are the Azure Firewall SKUs and what does Premium add?
**A:** Basic, Standard and Premium. Premium adds TLS inspection, IDPS, URL filtering and web categories.

**Q4101.** What does a Cosmos DB account SLA reach with multi-region configuration?
**A:** Up to 99.999% for read availability (and for write availability with multi-region writes). Single-region accounts have a lower SLA, so the SLA depends on configuration.

---

## 7.6 Recently Changed or Retired Services

**Q4102.** What is Azure Active Directory called now?
**A:** Microsoft Entra ID. Features are unchanged by the rename; exam questions may use either name, and related names changed too (Entra Connect, Entra Domain Services, Entra External ID).

**Q4103.** What replaced the Log Analytics agent (MMA/OMS agent)?
**A:** Azure Monitor Agent (AMA) with data collection rules. The legacy Log Analytics agent was retired on August 31, 2024.

**Q4104.** What happened to Azure Automation Update Management?
**A:** It was retired (August 31, 2024) and replaced by Azure Update Manager, which works for Azure VMs and Arc-enabled servers.

**Q4105.** What is the status of the Basic SKU Azure Load Balancer?
**A:** Retired on September 30, 2025. Use Standard Load Balancer, which is secure by default and supports zones; NSGs are required to allow inbound traffic.

**Q4106.** What is the status of Application Gateway v1 SKUs?
**A:** Retired (April 2026). Migrate to Application Gateway v2 for autoscaling, zone redundancy and the newer WAF.

**Q4107.** What is the status of Azure Blueprints?
**A:** Deprecated; use Template Specs with Deployment Stacks, plus Azure Policy and landing zone accelerators, instead.

**Q4108.** What is changing with default outbound access for VMs?
**A:** Implicit default outbound internet access is being retired, and new virtual networks default to private subnets. Use explicit outbound: NAT Gateway (preferred), a load balancer with outbound rules, a public IP, or a firewall.

**Q4109.** What is the recommended explicit outbound option for a subnet that needs scalable SNAT?
**A:** NAT Gateway. It gives predictable public IPs and far more SNAT ports than load balancer default SNAT.

**Q4110.** What is happening to Azure Cache for Redis?
**A:** Microsoft is moving customers to Azure Managed Redis, and the older Azure Cache for Redis tiers are on a retirement path. For new designs, choose Azure Managed Redis.

**Q4111.** What happened to Azure AD B2C for new customers?
**A:** It is no longer sold to new customers (since May 2025); new customer identity projects use Microsoft Entra External ID. Existing B2C tenants continue to be supported.

**Q4112.** What happened to classic Azure CDN offerings?
**A:** Azure CDN from Edgio was retired, and the Azure CDN Standard (classic) products are on a retirement path. Azure Front Door Standard and Premium is the recommended replacement.

**Q4113.** What replaced the Azure AD Graph API and the MSOnline and AzureAD PowerShell modules?
**A:** Microsoft Graph API and the Microsoft Graph PowerShell SDK. The old modules are retired or being retired, so scripts must be migrated.

**Q4114.** What is happening to legacy per-user MFA and SSPR policy settings in Entra?
**A:** They are being migrated into the unified Authentication Methods policy. Design for Conditional Access with authentication strengths rather than legacy per-user MFA.

**Q4115.** What is the status of Basic SKU public IP addresses?
**A:** Retired on September 30, 2025 (like Basic Load Balancer). Use Standard SKU public IPs, which are static and zone-aware.

**Q4116.** What happened to Azure Data Lake Storage Gen1?
**A:** It was retired in February 2024. Use ADLS Gen2, which is Blob Storage with hierarchical namespace.

**Q4117.** What is the current name of Azure Security Center and Azure Defender?
**A:** Microsoft Defender for Cloud, which combines CSPM (posture management) and CWPP (workload protection plans).

**Q4118.** What is the recommended replacement for the Azure AD Connect product name?
**A:** Microsoft Entra Connect (Connect Sync), with Entra Cloud Sync as the lightweight, agent-based alternative.

**Q4119.** Which Application Insights model is retired?
**A:** Classic Application Insights (not backed by a Log Analytics workspace). Use workspace-based Application Insights.

**Q4120.** Which Azure Monitor-related alert type moved from classic to modern?
**A:** Classic metric and log alerts were retired in favor of modern Azure Monitor alerts and action groups. Design new alerting with the current alert rules.

**Q4121.** What is the status of Azure Virtual WAN, ExpressRoute and VPN Gateway Basic SKU for VPN?
**A:** The Basic VPN Gateway SKU is being retired in favor of VpnGw1 and higher (including AZ SKUs). Plan for VpnGw SKUs in new designs.

**Q4122.** What are Azure Policy guest configuration and Azure Automation State Configuration status?
**A:** Azure Automation State Configuration is being replaced by Azure Machine Configuration (guest configuration), which uses Azure Policy for in-guest settings. Use Machine Configuration for new designs.

**Q4123.** What is the exam-safe way to answer when an old service name appears in a question stem?
**A:** Map it to the current service and pick the modern option. Retired or deprecated SKUs (Basic LB, App Gateway v1, MMA, Blueprints) are almost never the correct answer for a new design.

---
