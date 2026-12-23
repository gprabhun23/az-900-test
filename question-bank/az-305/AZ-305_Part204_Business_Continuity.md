# AZ-305 Part 204 — Design Business Continuity

**Covers:** RTO/RPO/RLO, SLAs and composite SLA math, availability sets/zones/region pairs, Azure Backup, Site Recovery, SQL/Cosmos DB/Storage resiliency, global failover routing, DR strategies, resilience testing and Well-Architected reliability.

---

## 4.1 RTO, RPO, RLO and Reliability Fundamentals

**Q3533.** What does Recovery Time Objective (RTO) measure?
**A:** RTO is the maximum acceptable time from the start of an outage until the workload is restored and usable. It is a time-to-recover target, so it drives failover automation and standby readiness.

**Q3534.** What does Recovery Point Objective (RPO) measure?
**A:** RPO is the maximum acceptable amount of data loss, expressed as time (for example 15 minutes of transactions). It drives backup frequency and replication method, not how fast you restart.

**Q3535.** What is a Recovery Level Objective (RLO)?
**A:** RLO defines the granularity of recovery, meaning which items must be recoverable (a whole region, one VM, a single database, a table, a file or a mailbox item). It is why you may need item-level restore instead of a full failover.

**Q3536.** A business owner says "we can lose at most 5 minutes of orders and must be serving again within 30 minutes." Which is the RPO and which is the RTO?
**A:** RPO is 5 minutes (data loss tolerance) and RTO is 30 minutes (downtime tolerance). Nightly backups fail the RPO even if restore is fast.

**Q3537.** Which objective decides whether you can use periodic backups alone or need continuous replication?
**A:** RPO. If tolerable data loss is smaller than the backup interval, you need replication or log shipping such as geo-replication, ASR or SQL log backups.

**Q3538.** Which objective decides between a cold, warm or hot standby environment?
**A:** RTO. A short RTO needs resources already deployed and running (warm or hot), while a long RTO can use a cold rebuild from IaC and backups.

**Q3539.** What is the difference between high availability and disaster recovery?
**A:** HA keeps a workload running through local component or datacenter failures (availability sets, zones, redundant instances) with near-zero downtime. DR recovers the workload after a major event such as the loss of a region, usually in another region.

**Q3540.** Why is Azure Site Recovery not a substitute for Azure Backup?
**A:** ASR replicates the current state to another region for low-RTO failover, so corruption, deletion or ransomware is replicated too. Backup keeps point-in-time history that you can roll back to.

**Q3541.** How do Maximum Tolerable Downtime (MTD) and RTO relate?
**A:** MTD is the longest outage the business can survive before serious harm, and the RTO must be set shorter than it. The gap leaves room for work recovery tasks such as validating data and reconnecting integrations.

**Q3542.** A cost-sensitive architect wants every workload to have a 5-minute RTO. What is the right design approach?
**A:** Tier workloads by business criticality and assign RTO/RPO per tier, because lower objectives cost much more (duplicate capacity, data transfer, licensing). Applying the strictest target everywhere is wasteful.

**Q3543.** What should you do before choosing Azure resiliency features for a new workload?
**A:** Run a business impact analysis, identify critical user flows and their reliability targets, and perform failure mode analysis on each component. Technology choices then follow from the targets, not the other way round.

**Q3544.** What is failure mode analysis (FMA) in the Well-Architected Framework?
**A:** FMA identifies the ways each component and dependency can fail, the impact on user flows, and the mitigation or detection for each. It is the main input to redundancy and self-healing design.

**Q3545.** What is the relationship among SLI, SLO and SLA?
**A:** An SLI is a measured indicator (such as the success rate of requests), an SLO is the internal target for it, and an SLA is the contractual commitment, usually looser than the SLO. Set your SLO tighter than the SLA you promise customers.

**Q3546.** What is an error budget?
**A:** It is the allowed unreliability implied by the SLO (100% minus the target), for example about 21.6 minutes per 30 days at 99.95%. Teams spend it on releases and risk, and freeze risky changes when it is exhausted.

**Q3547.** Which two mechanisms give RPO of zero inside a region for Azure data services?
**A:** Synchronous replication across zones or replicas, such as ZRS storage and zone-redundant Business Critical SQL Database. Asynchronous cross-region replication generally cannot guarantee RPO of zero.

**Q3548.** Which Azure database configuration can offer RPO of zero across regions?
**A:** Cosmos DB with Strong consistency and a single write region, because writes are committed across regions before acknowledgment. It costs write latency, and Strong is not available with multi-region writes.

**Q3549.** Why must a DR plan be tested regularly?
**A:** Untested plans fail on stale runbooks, missing permissions, quota limits and unmapped dependencies, so the real RTO is unknown. Scheduled test failovers and game days turn the target into a measured number.

---

## 4.2 SLAs and Composite SLA Math

**Q3550.** How do you calculate the composite SLA for components that are all required in a request path (series)?
**A:** Multiply the SLAs. For example 99.95% x 99.99% = 0.9995 x 0.9999 = 0.99940005, so about 99.94%. A chain is always less available than its weakest link.

**Q3551.** How do you calculate the composite SLA for two independent redundant instances where either one can serve (parallel)?
**A:** Use 1 - (1 - a)(1 - b). Two 99.9% instances give 1 - 0.001 x 0.001 = 99.9999%, assuming independent failures.

**Q3552.** A web app (99.95%), SQL Database (99.99%) and a storage account (99.9%) are all required in series. What is the composite SLA?
**A:** 0.9995 x 0.9999 x 0.999 = 0.99840065, so about 99.84%. The storage tier drags the result below even the 99.9% weakest component.

**Q3553.** Three required services each have a 99.9% SLA in series. What is the composite?
**A:** 0.999 cubed = 0.997003, about 99.70%. That is roughly 2.2 hours of allowed downtime per month instead of 43 minutes.

**Q3554.** Two regions each run the same app tier with 99.95% SLA, load balanced in parallel. What is the combined tier availability?
**A:** 1 - (0.0005 x 0.0005) = 1 - 0.00000025 = 99.999975%. This ignores the global router and shared dependencies, so real availability is lower.

**Q3555.** The two-region app tier above (99.999975%) is fronted by Azure Front Door (99.99%) in series. What is the result?
**A:** 0.99999975 x 0.9999 is about 0.99989975, so roughly 99.99%. The single global entry point becomes the bottleneck, which is why the parallel gain is mostly capped.

**Q3556.** Two Azure Front Door endpoints with 99.99% each are required in series with a database also at 99.99%. Is a 99.99% composite achievable?
**A:** No. 0.9999 x 0.9999 = 0.99980001, about 99.98%, and any series chain with 99.99% parts cannot reach 99.99%. You must remove a serial dependency or make that tier redundant in parallel.

**Q3557.** How much downtime does a 99.9% SLA allow per month (30 days) and per year?
**A:** About 43.2 minutes per 30-day month and about 8.76 hours per year. (43,200 minutes x 0.001 and 8,760 hours x 0.001.)

**Q3558.** How much downtime does a 99.95% SLA allow per month and per year?
**A:** About 21.6 minutes per 30-day month and about 4.38 hours per year.

**Q3559.** How much downtime does a 99.99% SLA allow per month and per year?
**A:** About 4.32 minutes per 30-day month and about 52.6 minutes per year.

**Q3560.** How much downtime does 99.999% allow per year?
**A:** About 5.26 minutes per year (525,600 minutes x 0.00001). This level is only realistic with multi-region active-active design and no serial single points of failure.

**Q3561.** What are the Azure VM SLAs for a single VM, availability set and availability zones?
**A:** A single VM with Premium SSD or Ultra disks is 99.9%, two or more VMs in an availability set is 99.95%, and two or more VMs across zones is 99.99%. A single VM on standard HDD is only 95% and on standard SSD 99.5%.

**Q3562.** Two VMs in separate zones each have a 99.9% single-instance SLA. Math gives 99.9999% in parallel, yet Azure publishes 99.99%. Why?
**A:** The published SLA is a conservative contractual figure that accounts for shared control-plane and correlated failures. Always design to the published SLA, not to idealized parallel math.

**Q3563.** A cache failure only slows the app, which falls back to the database. Should the cache SLA be multiplied into the composite SLA?
**A:** No, only dependencies whose failure makes the user flow unavailable belong in the series. Graceful degradation removes a component from the critical path.

**Q3564.** How can you stop a backend's availability from being multiplied into the front end's availability?
**A:** Decouple with asynchronous messaging such as Service Bus or Storage queues so the front end only needs the queue to accept requests. Backend downtime then delays processing instead of failing user requests.

**Q3565.** Does an Azure SLA guarantee a recovery time or prevent data loss?
**A:** No. An SLA promises service availability and gives service credits when missed. RTO and RPO must be engineered by you.

**Q3566.** Do preview services and free tiers carry the standard financially backed SLA?
**A:** Generally no. Preview features and free tiers (for example AKS Free tier) have no financially backed SLA, so they should not sit in a path that has an SLA target.

**Q3567.** Single-region Cosmos DB, multi-region Cosmos DB with a single write region, and multi-region with multi-region writes have which availability SLAs?
**A:** Single region is 99.99%, multi-region single-write gives 99.999% read availability (99.99% for writes), and multi-region writes give 99.999% for both reads and writes. Adding regions is what raises the SLA.

**Q3568.** Which Azure SQL Database configuration has the highest availability SLA?
**A:** Business Critical (or Premium) with zone redundancy at 99.995%, versus 99.99% for other configurations. Its Always On replicas are spread across zones.

**Q3569.** A requirement says "99.99% availability for the whole solution made of an app tier, a database and a global router, each 99.99%". What do you conclude?
**A:** The series composite is 0.9999 cubed, about 99.97%, so the target is unmet. Reduce the number of serial components, add redundancy in parallel, or negotiate the target.

---

## 4.3 Availability Sets, Zones and Region Pairs

**Q3570.** What are fault domains and update domains in an availability set?
**A:** A fault domain is a group sharing power and network (rack-level failure), and an update domain is a group rebooted together during planned maintenance. VMs are spread across both to survive hardware failures and host updates.

**Q3571.** What failure does an availability set NOT protect against?
**A:** A whole datacenter failure, because all fault domains are inside one datacenter. Use availability zones or multiple regions for that.

**Q3572.** How many fault domains and update domains can an availability set use?
**A:** Up to 3 fault domains (2 in some regions) and up to 20 update domains, with 5 update domains by default. VMs are distributed round-robin across them.

**Q3573.** Can a VM be in both an availability set and an availability zone?
**A:** No. They are mutually exclusive placement options, so you choose zones where available and availability sets only in regions or SKUs that lack zones.

**Q3574.** What does an availability set cost?
**A:** Nothing extra, you pay only for the VMs. It is the cheapest option for in-datacenter redundancy but gives the lower 99.95% SLA.

**Q3575.** Why do you need at least two VMs for the availability set SLA?
**A:** The 99.95% SLA applies to two or more instances in the same set, because a single VM cannot be moved around maintenance or failure. One VM only qualifies for the single-instance SLA.

**Q3576.** What is an availability zone?
**A:** A physically separate location within a region with independent power, cooling and networking, made of one or more datacenters. Zone-enabled regions have a minimum of three zones.

**Q3577.** Why is physical zone 1 in your subscription possibly different from zone 1 in another subscription?
**A:** Logical zone numbers are mapped to physical zones per subscription to balance load. Use the zone mapping API (availability zone peering) if two subscriptions must be co-located in the same physical zone.

**Q3578.** Which has a higher SLA for VMs, availability sets or availability zones?
**A:** Availability zones at 99.99% versus 99.95%. The zone design survives a datacenter-level event, which a set cannot.

**Q3579.** What is a region pair?
**A:** A pair of Azure regions in the same geography, typically hundreds of miles apart, used for geo-redundant services. Updates are rolled out to one region of a pair at a time, and during a broad outage one region per pair is prioritized for recovery.

**Q3580.** Which Azure features depend on the region pair, so you cannot pick the target region?
**A:** GRS/GZRS storage replication and Azure Backup cross-region restore replicate to the paired region. ASR, SQL failover groups and Cosmos DB let you pick any region.

**Q3581.** Do all Azure regions have a paired region?
**A:** No. Some newer regions have availability zones but no pair, so you must design your own cross-region strategy for them using services that let you choose the secondary.

**Q3582.** Why can a region pair help with data residency?
**A:** Pairs are normally inside the same geography, so GRS data stays within the same compliance boundary (Brazil South being an exception). Verify the pair when residency rules are strict.

**Q3583.** A workload needs sub-millisecond node-to-node latency. How does using zones affect that choice?
**A:** Cross-zone round trips are low but higher than within one datacenter, so proximity placement groups give the lowest latency at the price of reduced zone resilience. Decide by whether the latency or the resilience requirement dominates.

**Q3584.** When should you choose availability zones instead of multiple regions?
**A:** Use zones to survive datacenter failures with synchronous replication, low latency and no data-loss risk. Use multiple regions to survive a regional disaster or to meet geographic latency or sovereignty needs.

**Q3585.** A region lacks availability zones. How do you get high availability for IaaS there?
**A:** Use an availability set with at least two VMs behind a Standard Load Balancer. For disaster recovery, replicate to another region using ASR.

**Q3586.** Which Azure services are non-regional (always available) and not tied to a single region or zone?
**A:** Examples are Microsoft Entra ID, Azure DNS, Traffic Manager and Azure Front Door, which are globally distributed. You do not deploy them to a zone.

**Q3587.** Is an Azure Resource Group tied to the resource locations inside it?
**A:** No. The resource group has its own location only for metadata, and if that region is down you may not manage the group's resources even if they run elsewhere. Place the group in a region you expect to be healthy.

---

## 4.4 Zone-Redundant vs Zonal Services and Compute Across Zones

**Q3588.** What is the difference between a zonal and a zone-redundant service?
**A:** Zonal means you pin a resource to one specific zone and own the cross-zone design. Zone-redundant means the platform replicates or spreads it across zones automatically.

**Q3589.** Give examples of zonal and zone-redundant resources.
**A:** A VM or managed disk deployed in zone 2 is zonal, while ZRS storage, zone-redundant SQL Database and Standard Load Balancer with zone-redundant frontend are zone-redundant. Zone-redundant resources survive one zone loss without your intervention.

**Q3590.** What do you deploy to survive loss of one zone for an IaaS web tier?
**A:** At least two VMs (preferably three) in different zones, or a zone-spanning Virtual Machine Scale Set, behind a zone-redundant Standard Load Balancer or Application Gateway v2. Use ZRS disks or replication for data.

**Q3591.** How do you make a VM Scale Set zone resilient?
**A:** Create it with flexible orchestration across two or three zones, so instances are spread evenly. Zone balancing and fault-domain spreading keep capacity available when one zone is lost.

**Q3592.** What is the downside of a VMSS pinned to a single zone?
**A:** It has no protection from a zone outage. Spread across zones, or deploy one scale set per zone with a load balancer in front.

**Q3593.** Which App Service plans support zone redundancy?
**A:** Premium v2, v3 and v4 plans and Isolated v2 (App Service Environment v3) in zone-enabled regions. Instances are spread across zones, and zone redundancy is chosen when the plan is created.

**Q3594.** How do you make AKS survive a zone outage?
**A:** Create node pools spanning multiple zones at creation time, use pod topology spread constraints, and use zone-redundant (ZRS) disks for persistent volumes. LRS disks are bound to one zone, so a pod cannot reattach them in another zone.

**Q3595.** What AKS SLA applies with the Standard tier and availability zones?
**A:** The Standard tier Uptime SLA is 99.95% for clusters using availability zones and 99.9% without them. The Free tier has no SLA.

**Q3596.** Why does a zone-spanning AKS pool with LRS Azure Disk PVs still fail over poorly?
**A:** The disk lives in one zone, so a replacement pod scheduled in another zone cannot mount it. Use ZRS disks, Azure Files ZRS or replicate at the application layer.

**Q3597.** Which Load Balancer SKU supports availability zones and a 99.99% SLA?
**A:** Standard Load Balancer, with a zone-redundant frontend IP, while Basic has no zones or SLA. Basic Load Balancer is retired and should not be used in new designs.

**Q3598.** Which Application Gateway SKU is zone-redundant?
**A:** Application Gateway v2 (Standard_v2 and WAF_v2) can be deployed across zones with autoscale. v1 has no zone support.

**Q3599.** What must you consider for Azure Firewall and VPN Gateway for zone resiliency?
**A:** Azure Firewall must be deployed with multiple zones selected at creation, and VPN or ExpressRoute gateways need AZ gateway SKUs. A non-zonal gateway is a single point of failure for hybrid connectivity.

**Q3600.** How do you protect VM data against zone failure without ASR?
**A:** Use ZRS managed disks (Premium SSD and Standard SSD support ZRS), which replicate synchronously across three zones. A VM can be re-created in another zone and attach the disk.

**Q3601.** Azure SQL Database zone redundancy: what changes for the architect?
**A:** The replicas are placed in different zones, so a zone outage causes automatic failover with no data loss and no connection string change. It is supported for General Purpose, Business Critical, Premium and Hyperscale in zone-enabled regions.

**Q3602.** What are the zone options for Azure Database for PostgreSQL or MySQL Flexible Server?
**A:** Zone-redundant high availability places a synchronous standby in another zone, while same-zone HA keeps it in the same zone. Zone-redundant HA gives automatic failover to the standby.

**Q3603.** What does Azure Key Vault do for zone resiliency?
**A:** In regions with zones it is automatically zone-redundant, and contents are replicated to the paired region where it fails over read-only during a regional outage. No extra configuration is needed.

**Q3604.** How do you keep capacity available in a recovery zone or region?
**A:** Use on-demand capacity reservations, which guarantee compute capacity for a VM size in a location and zone. ASR can target a capacity reservation so failover does not hit allocation failures.

**Q3605.** What is the key guidance about zonal services in a multi-tier app?
**A:** Align the tiers, so a zone failure takes out a whole stack instead of causing cross-zone dependencies, or ensure all tiers are zone-redundant. Mixed designs create hidden single points of failure.

**Q3606.** For Azure Container Registry, which tier supports zone redundancy and geo-replication?
**A:** Premium. Geo-replication gives a single registry with regional replicas so clusters pull images from the nearest healthy region.

**Q3607.** How can Azure Cache for Redis be made resilient?
**A:** Premium, Enterprise and Enterprise Flash support zone redundancy, and geo-replication gives cross-region copies. The Basic tier has no replica and no SLA.

## 4.5 Azure Backup

**Q3608.** Which vault type protects Azure VMs, SQL Server in Azure VMs and Azure Files?
**A:** A Recovery Services vault. Backup vaults cover newer workloads such as blobs, managed disks and PostgreSQL.

**Q3609.** Which vault type do you use for Azure Managed Disks and AKS backup?
**A:** A Backup vault. A Recovery Services vault does not protect these workloads.

**Q3610.** What does a backup policy define?
**A:** How often backups run and how long recovery points are kept. Set frequency from the RPO and retention from compliance needs.

**Q3611.** How do you back up files and folders from an on-premises Windows server with the least infrastructure?
**A:** Install the MARS agent and send backups to a Recovery Services vault. MABS is only needed for application-aware or multi-server protection.

**Q3612.** When do you choose Microsoft Azure Backup Server (MABS)?
**A:** For on-premises application workloads such as SQL Server, SharePoint, Exchange or Hyper-V VMs with local disk staging. The MARS agent alone is not application-aware for these.

**Q3613.** How do you get frequent log backups for SQL Server running in an Azure VM?
**A:** Use Azure Backup for SQL Server in Azure VMs, which supports log backups every 15 minutes. VM snapshots alone cannot give that RPO.

**Q3614.** What is cross-region restore in Azure Backup?
**A:** It lets you restore in the paired region from a geo-redundant vault without waiting for Microsoft to declare a failover. The vault must use GRS with the feature enabled.

**Q3615.** A company must keep backups safe even if an administrator account is compromised. What do you recommend?
**A:** Immutable vaults, soft delete and multi-user authorization with Resource Guard. RBAC alone does not stop a compromised privileged account.

**Q3616.** What does multi-user authorization add to Azure Backup?
**A:** Critical operations need permission on a Resource Guard owned by a second person or team. It prevents one admin from disabling protection alone.

**Q3617.** What does soft delete do for backups?
**A:** Deleted backup data is retained for a recovery window before permanent removal. It protects against accidental or malicious deletion.

**Q3618.** What is the difference between operational and vaulted backup for blobs?
**A:** Operational backup keeps data in the source storage account using point-in-time restore. Vaulted backup copies it to a vault, so it survives loss of the source account.

**Q3619.** What is the key limitation of Azure Files share snapshots as your only backup?
**A:** Snapshots live in the same storage account, so losing the account loses them. Use vaulted backup where that risk matters.

**Q3620.** What can AKS backup protect?
**A:** Kubernetes cluster resources and persistent volumes on supported disks, into a Backup vault. Source code and images should still come from Git and a replicated registry.

**Q3621.** Which tool gives one view of backup and disaster recovery across many subscriptions?
**A:** Azure Business Continuity Center. It shows protection gaps, policies and jobs centrally.

**Q3622.** How do you enforce backup on every production VM?
**A:** Assign Azure Policy with DeployIfNotExists to enable backup on VMs with the chosen tag. A manual checklist misses new VMs.


## 4.6 Azure Site Recovery

**Q3623.** What does Azure Site Recovery do?
**A:** It continuously replicates machines to another location and orchestrates failover and failback. It is for disaster recovery, not long-term retention.

**Q3624.** Which sources can Site Recovery replicate to Azure?
**A:** Azure VMs between regions or zones, VMware VMs, Hyper-V VMs and physical servers.

**Q3625.** What is a recovery plan in Site Recovery?
**A:** An ordered grouping of machines with scripts and manual steps for failover. It brings up databases before application and web tiers.

**Q3626.** How do you test disaster recovery without affecting production?
**A:** Run a test failover into an isolated virtual network. Production and ongoing replication continue untouched.

**Q3627.** What must be planned besides VM replication for a successful regional failover?
**A:** Networking, DNS, identity, secrets and dependent PaaS services in the target region. Replicated VMs alone do not make an application work.

**Q3628.** What is failback?
**A:** Returning the workload to the primary site after it recovers, replicating the changes made while failed over.

**Q3629.** A workload needs recovery of IaaS VMs in another region within minutes to a couple of hours. What fits best?
**A:** Azure Site Recovery. Restoring from backup is usually slower and has a larger data loss window.

**Q3630.** When is Site Recovery the wrong tool for a database?
**A:** When the database has native replication such as SQL Always On or active geo-replication. Native replication gives better consistency and RPO.


## 4.7 Database Continuity

**Q3631.** What does point-in-time restore do in Azure SQL Database?
**A:** It restores to a new database at any moment in the retention period. It protects against data mistakes, which replication would simply copy.

**Q3632.** How long can automated short-term backups be retained for Azure SQL Database?
**A:** Up to 35 days, with a default of 7. The Basic tier is limited to 7 days.

**Q3633.** Azure SQL backups must be kept for 7 years. What do you use?
**A:** Long-term retention (LTR). It supports up to 10 years.

**Q3634.** How do failover groups differ from active geo-replication?
**A:** Failover groups add group failover and listener endpoints that stay the same after failover. Active geo-replication needs the application to change its connection target.

**Q3635.** Which cross-region option does SQL Managed Instance use?
**A:** Failover groups. Active geo-replication is a SQL Database feature.

**Q3636.** A requirement says the app connection string must not change after a database regional failover. What do you recommend?
**A:** A failover group and its listener endpoint. Manual geo-replication would need a configuration change.

**Q3637.** What is geo-restore?
**A:** Restoring a database from geo-replicated backups in another region. It is cheap but has a much higher RPO and RTO than geo-replication.

**Q3638.** Why does multi-region Cosmos DB not protect against an accidental delete?
**A:** The delete replicates to every region. You need backup and point-in-time restore.


## 4.8 Unstructured Data Continuity

**Q3639.** Which redundancy survives both a zone failure and a region failure with zones in the primary?
**A:** GZRS. GRS uses only local redundancy in the primary region.

**Q3640.** What does RA-GRS or RA-GZRS add?
**A:** Read access to the secondary region at all times. The application must be coded to use the secondary endpoint.

**Q3641.** What happens to data during a customer-managed storage account failover?
**A:** Writes not yet copied to the secondary can be lost because geo-replication is asynchronous. Check the Last Sync Time before failing over.

**Q3642.** Which features protect blobs from accidental overwrite or delete?
**A:** Blob versioning, soft delete and point-in-time restore. Redundancy alone copies the mistake.

**Q3643.** How do you meet a write-once, read-many requirement for backup files in Blob Storage?
**A:** Use immutability policies with time-based retention or legal hold. A resource lock does not stop data from being changed.


## 4.9 Application and Network Failover

**Q3644.** Which service gives global HTTP failover with WAF and edge acceleration?
**A:** Azure Front Door. Traffic Manager only answers DNS and does not proxy traffic.

**Q3645.** When is Traffic Manager the right choice for failover?
**A:** For DNS-based failover of any protocol or external endpoints. Remember that client DNS caching delays the switch.

**Q3646.** What is an active-active design?
**A:** Two or more regions serve traffic at once. It gives the lowest RTO but costs more and needs a plan for data conflicts.

**Q3647.** What is an active-passive design?
**A:** One region serves traffic and another takes over on failure. It is simpler and cheaper but recovery takes longer.

**Q3648.** What is the difference between pilot light and warm standby?
**A:** Pilot light keeps only core data and minimal services ready. Warm standby runs a scaled-down full copy that can scale up quickly.

**Q3649.** What is the cheapest DR approach when an RTO of 24 hours is acceptable?
**A:** Backup and redeploy with infrastructure as code. Paying for a running standby is unnecessary.

**Q3650.** Why is infrastructure as code part of a DR strategy?
**A:** It rebuilds the environment consistently in another region. Manual rebuilds are slow and drift from production.

**Q3651.** Why are queues useful for resiliency?
**A:** Work waits safely while a downstream component is down. Synchronous calls would fail immediately.

**Q3652.** Which service injects faults to validate resiliency?
**A:** Azure Chaos Studio. Load testing checks capacity, while chaos experiments check failure behaviour.

**Q3653.** What is a health endpoint used for in failover?
**A:** Load balancers and Front Door probe it to route away from unhealthy instances. It should check critical dependencies without being expensive.
