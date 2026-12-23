# AZ-305 Part 206 — Design Infrastructure: Migrations and Networks

**Covers:** Cloud Adoption Framework, landing zones, migration strategies, Azure Migrate, database and data transfer migration, hybrid licensing, Azure VMware Solution, VNet design, hybrid connectivity, network security, private access, routing, load balancing, global traffic distribution, and network monitoring and performance.

---

## 6.1 Cloud Adoption Framework and Landing Zones

**Q3869.** Name the Cloud Adoption Framework methodologies in order of a typical journey.
**A:** Strategy, Plan, Ready, Adopt (Migrate or Innovate), with Govern, Manage and Secure running across the journey. Strategy and Plan answer why and what, Ready builds the environment, and Adopt moves or builds the workloads.

**Q3870.** A CIO asks you to document the business motivations, expected outcomes and business justification before any technical work starts. Which CAF phase is this?
**A:** Strategy. It captures motivations, business outcomes, the financial case and success metrics, so technical choices later can be traced back to a business reason.

**Q3871.** Which CAF phase produces the digital estate inventory, skills readiness plan and initial adoption backlog?
**A:** Plan. It turns the strategy into a concrete, prioritized plan, which is why discovery tools like Azure Migrate feed it rather than the Ready phase.

**Q3872.** What is the purpose of the Ready phase?
**A:** It prepares the Azure environment, mainly by designing and deploying a landing zone, before workloads arrive. Skipping it leads to ad hoc subscriptions with no consistent networking, identity or policy.

**Q3873.** In the Adopt phase, how do Migrate and Innovate differ?
**A:** Migrate moves existing workloads, usually with minimal change, while Innovate builds new cloud-native solutions. Both rely on the same landing zone.

**Q3874.** What is the difference between the Govern and Manage methodologies?
**A:** Govern defines guardrails such as policy, cost control and risk management, while Manage defines the operations baseline such as monitoring, backup and business continuity. Govern limits what can be deployed, Manage keeps what is deployed healthy.

**Q3875.** Why does CAF include a separate Secure methodology?
**A:** Security spans every phase, covering posture, access, data protection and threat response, and needs its own ownership rather than being left as a governance sub-topic. It aligns with a zero trust approach of verify explicitly, least privilege and assume breach.

**Q3876.** What is an Azure landing zone?
**A:** A pre-configured environment of subscriptions, management groups, networking, identity, policy and monitoring in which workloads are deployed consistently. It is designed to be scalable, modular and governed from day one.

**Q3877.** Distinguish platform landing zones from application landing zones.
**A:** Platform landing zones hold shared services such as connectivity, identity and management, owned by a central platform team. Application landing zones are subscriptions where workload teams deploy, inheriting guardrails from the management group above them.

**Q3878.** Describe the typical Azure Landing Zone management group hierarchy.
**A:** An intermediate root group sits under the tenant root and contains Platform (Identity, Management, Connectivity), Landing Zones (Corp and Online), Sandbox and Decommissioned. Policy assigned at a group is inherited by all subscriptions beneath it.

**Q3879.** How do the Corp and Online landing zone management groups differ?
**A:** Corp hosts internal workloads connected privately to the hub and on-premises, with policies such as denying public IPs. Online hosts internet-facing workloads that may be directly exposed, with different network policy.

**Q3880.** Requirement: workloads in the Corp landing zone must never receive a public IP address on a NIC. What is the best control?
**A:** Assign an Azure Policy with a Deny effect at the Corp management group. It is preventive and inherited by every present and future subscription, unlike audit policies or documentation.

**Q3881.** What belongs in the Connectivity subscription of the platform landing zones?
**A:** Shared network services such as the hub VNet or Virtual WAN hub, VPN and ExpressRoute gateways, Azure Firewall, Bastion, DDoS plan and Private DNS zones. Centralizing them avoids every workload team building its own.

**Q3882.** Why does Azure Landing Zone guidance use one subscription per workload or environment instead of one large shared subscription?
**A:** The subscription is the unit of scale, billing, RBAC and policy boundary, and it avoids hitting subscription limits. Separate subscriptions give blast-radius isolation and cleaner cost allocation.

**Q3883.** Which deployment options exist for implementing the Azure Landing Zone reference architecture?
**A:** Portal-based accelerator, Bicep, and Terraform modules, including Azure Verified Modules. Infrastructure as code is preferred so the platform is versioned and reproducible.

**Q3884.** In a landing zone design, what is the difference between Azure Policy effects Deny and DeployIfNotExists?
**A:** Deny blocks a non-compliant request outright, while DeployIfNotExists remediates by deploying a missing related resource such as diagnostic settings. Use Deny to forbid configurations and DeployIfNotExists to enforce required add-ons.

---

## 6.2 Migration Strategies (the Rs)

**Q3885.** Name the migration strategies commonly called the Rs.
**A:** Rehost, Refactor (replatform), Rearchitect, Rebuild and Replace, plus Retire and Retain from rationalization. They run from least change and fastest to most change and most cloud benefit.

**Q3886.** What is rehost and when is it appropriate?
**A:** Rehost is lift-and-shift of servers to Azure VMs with no code change. Choose it when speed matters, for example a datacenter exit deadline or unsupported vendor software.

**Q3887.** A web app runs on IIS with a local SQL Server and you want managed hosting with minimal code changes. Which R is this?
**A:** Refactor, or replatform, moving to App Service and Azure SQL Database or Managed Instance. You gain PaaS patching and scaling without redesigning the application.

**Q3888.** A monolith will be decomposed into microservices on AKS to scale components independently. Which strategy?
**A:** Rearchitect. It changes the application architecture significantly, unlike refactor which keeps the structure.

**Q3889.** When do you choose rebuild?
**A:** When the application is rewritten cloud-native, for example as Functions, containers and Cosmos DB, because the old design or platform cannot meet future needs. It has the highest cost and effort and the highest long-term agility.

**Q3890.** What does replace mean in migration, and give an example?
**A:** Replacing a custom or aging application with a SaaS product, such as moving an on-premises email or CRM system to Microsoft 365 or Dynamics 365. You migrate data and configuration, not the application.

**Q3891.** Discovery shows 40 servers with near-zero CPU, network and logins for 90 days. What is the right disposition?
**A:** Retire after confirming with owners, which removes cost and migration effort. Migrating unused servers is the most common waste in lift-and-shift programs.

**Q3892.** Give a valid reason for the retain disposition.
**A:** The workload needs ultra-low latency to on-premises equipment such as factory controllers, has regulatory restrictions, or was recently upgraded. Retained workloads can still be managed through Azure Arc.

**Q3893.** Why is dependency analysis needed before defining migration waves?
**A:** Servers that talk to each other must move together or have connectivity preserved, otherwise latency or broken flows appear after cutover. Dependency maps show which servers form an application group.

**Q3894.** Windows Server 2012 servers cannot be upgraded before end of support. What migration option reduces security risk without code change?
**A:** Rehost to Azure, where Extended Security Updates for those versions are available at no extra charge. Staying on-premises requires paying for ESU or running unsupported.

**Q3895.** Why should migration be planned in waves rather than one big bang?
**A:** Early waves with low-risk apps validate the landing zone, process and skills, and later waves reuse the lessons. A single cutover concentrates risk and rollback complexity.

---

## 6.3 Azure Migrate

**Q3896.** What is Azure Migrate?
**A:** A central hub for discovering, assessing and migrating servers, databases, web apps, VDI and data to Azure. It provides first-party and partner tools in one project.

**Q3897.** What is the Azure Migrate appliance used for?
**A:** A lightweight appliance deployed on-premises, for VMware, Hyper-V or physical servers, that performs agentless discovery and sends configuration and performance data to Azure. It is the discovery source for assessments.

**Q3898.** Compare agentless and agent-based dependency analysis.
**A:** Agentless uses the appliance and requires no software on the guests but is available for supported VMware, Hyper-V and physical scenarios. Agent-based installs the Microsoft Monitoring and Dependency agents with Log Analytics and works where agentless is not supported or deeper visibility is needed.

**Q3899.** What is the difference between performance-based and as-on-premises sizing in an assessment?
**A:** Performance-based recommends VM size from collected CPU, memory and disk usage, which avoids paying for oversized servers. As-on-premises copies the current configuration, which preserves overprovisioning.

**Q3900.** What does the confidence rating of an Azure Migrate assessment tell you?
**A:** How complete the collected performance data was for the assessed servers, so more data points over the performance history give higher confidence. Low confidence means size recommendations may not be reliable.

**Q3901.** Which assessment types does Azure Migrate provide?
**A:** Azure VM, Azure SQL, Azure App Service (web apps), Azure VMware Solution and others such as Azure Files. Each type checks readiness and estimates cost for its target.

**Q3902.** What is an Azure Migrate business case?
**A:** An analysis comparing on-premises total cost of ownership against Azure cost, including options like Hybrid Benefit and reserved instances, to justify the move. It supports the Strategy and Plan phases.

**Q3903.** How are VMware VMs migrated to Azure with Azure Migrate Server Migration?
**A:** Agentless replication through the Azure Migrate appliance, with delta replication until a planned cutover. This keeps downtime to the cutover window.

**Q3904.** How are Hyper-V VMs replicated by Azure Migrate Server Migration?
**A:** An Azure Site Recovery provider is installed on the Hyper-V hosts and replication is agentless at the guest level. No agent runs inside the VMs.

**Q3905.** How do you migrate physical servers or VMs from AWS or GCP with Azure Migrate?
**A:** Treat them as physical servers, using a replication appliance and the Mobility agent installed on each source machine. Agent-based replication is used because there is no hypervisor integration.

**Q3906.** Why run a test migration before cutover?
**A:** It creates a test VM from replicated data in an isolated VNet without affecting production or replication, so you can validate boot, application and networking. A successful test reduces the risk of a failed cutover.

**Q3907.** What does Azure Migrate offer for migrating ASP.NET web apps?
**A:** Web app assessment and migration to Azure App Service using the appliance for discovery. It targets IIS-hosted apps with little or no code change.

**Q3908.** What is the App Service Migration Assistant?
**A:** A free tool that scans an IIS web server for apps, checks compatibility with App Service and migrates them. Use it when you want to move individual sites without migrating the whole server.

**Q3909.** Azure Migrate or Azure Site Recovery for moving servers permanently to Azure?
**A:** Azure Migrate Server Migration, which is built for migration with assessments and cutover orchestration. Site Recovery is for disaster recovery replication and failover.

**Q3910.** Which Azure Migrate capability helps you choose between Azure SQL Database, SQL Managed Instance and SQL on VM?
**A:** The Azure SQL assessment, which evaluates readiness and recommends the target with the lowest cost that works. It uses discovery data of SQL instances and their features.

---

## 6.4 Database Migration

**Q3911.** Which Azure SQL target fits a SQL Server instance using SQL Agent jobs, cross-database queries and CLR with minimal changes?
**A:** SQL Managed Instance, which is nearly 100 percent compatible with the SQL Server engine at the instance level. SQL Database lacks instance-level features, so it needs code changes.

**Q3912.** When is SQL Server on an Azure VM the right target?
**A:** When you need OS-level access, unsupported versions or features, SSRS or SSIS on the same server, or third-party agents. You keep patching responsibility, which is the trade-off.

**Q3913.** When is Azure SQL Database the best target?
**A:** For databases with no instance-level dependencies that can use PaaS features like elastic pools, serverless and Hyperscale. It has the lowest management overhead.

**Q3914.** Which tool does Microsoft recommend for migrating SQL Server to Azure SQL targets, and what happened to Data Migration Assistant?
**A:** The Azure SQL migration extension in Azure Data Studio, with Azure Migrate for assessment at scale, which use Azure Database Migration Service underneath. Data Migration Assistant is the legacy assessment tool being replaced.

**Q3915.** What is Azure Database Migration Service?
**A:** A managed service that performs offline and online database migrations from multiple sources to Azure targets. Online mode keeps the source readable and syncs changes until cutover.

**Q3916.** A 3 TB SQL Server must move to SQL Managed Instance with minimal downtime. What are the options?
**A:** Azure DMS online migration using backups in Azure Storage, the Log Replay Service, or Managed Instance link, which uses a distributed availability group for near real-time replication. A plain backup and restore would need downtime for the whole restore.

**Q3917.** What is the Managed Instance link?
**A:** A feature using distributed availability groups to replicate from SQL Server to SQL Managed Instance in near real time. It supports online migration and, for some versions, a way back for rollback.

**Q3918.** Why does a migration to Azure SQL Database usually take more planning than to Managed Instance?
**A:** Instance-level features are missing, so the assessment may reveal blocking issues that need code or design changes. Managed Instance absorbs most of those.

**Q3919.** Which tool converts Oracle or Sybase schemas to SQL Server and Azure SQL?
**A:** SQL Server Migration Assistant, SSMA. It converts schema and code and assesses effort, then data is migrated with its tooling.

**Q3920.** What are three migration paths for an Oracle database?
**A:** Move to Azure Database for PostgreSQL using conversion tools such as Ora2Pg, convert to Azure SQL using SSMA, or keep Oracle on Azure VMs or Oracle Database@Azure. The right choice depends on whether the app can tolerate a change of engine.

**Q3921.** What is Oracle Database@Azure?
**A:** Oracle Exadata infrastructure and services running in Azure datacenters, deployed and billed through Azure, with low-latency access from Azure apps. It suits workloads that must stay on Oracle features.

**Q3922.** What are the current managed MySQL and PostgreSQL targets in Azure?
**A:** Azure Database for MySQL flexible server and Azure Database for PostgreSQL flexible server, because the single server deployment option was retired. Migrations from single server go to flexible server.

**Q3923.** How can you migrate PostgreSQL online into Azure Database for PostgreSQL flexible server?
**A:** Use the built-in migration service in the flexible server, which supports offline and online migrations from on-premises or other clouds. It avoids self-managed dump and restore for large databases.

**Q3924.** What is a common method for near-zero-downtime MySQL migration to flexible server?
**A:** Use Azure DMS or data-in replication to sync changes from the source until cutover. A mysqldump alone requires the source to stop writes.

**Q3925.** What is the usual path for moving MongoDB workloads to Azure Cosmos DB for MongoDB?
**A:** Use Azure Database Migration Service or native tools to copy data to the vCore or RU-based account. Validate driver and feature compatibility first.

**Q3926.** Which factor should push you to online instead of offline database migration?
**A:** A tight downtime window and a large database where a full copy takes longer than the maintenance window. Offline is simpler and cheaper when downtime is acceptable.

**Q3927.** Why does SQL Server 2012 or older often move to Azure before upgrade?
**A:** Extended Security Updates are free in Azure, so you remove security risk while scheduling the upgrade or modernization later. On-premises you pay for ESU.

---

## 6.5 Data Transfer and Hybrid Storage

**Q3928.** What is the rule of thumb for choosing offline over online data transfer?
**A:** If moving the data over the network would take more than about a week, or bandwidth is too limited or costly, use an offline Data Box. Always compute data size divided by sustained bandwidth, not link speed.

**Q3929.** How long does 100 TB take over a dedicated 100 Mbps link?
**A:** Roughly three months, which is why such transfers use Data Box. The same data would take about a day with 10 Gbps, but only if the link is truly sustained.

**Q3930.** Which Data Box device suits about 30 TB at a remote site with poor connectivity?
**A:** Data Box Disk, with up to 35 TB usable across SSDs that you copy to and ship back. Data Box at about 80 TB usable is the next step.

**Q3931.** What are Data Box, Data Box Heavy and their sizes?
**A:** Data Box is a rugged appliance with about 80 TB usable, and Data Box Heavy is a larger appliance for roughly a petabyte scale. Use multiple devices for even larger datasets.

**Q3932.** How does Data Box protect data in transit?
**A:** Data is AES-encrypted, devices are locked with a passkey and tamper evident, and the data is securely erased after upload. This makes shipping suitable for sensitive datasets.

**Q3933.** Which Data Box variation provides ongoing transfer from on-premises over the network?
**A:** Data Box Gateway, a virtual appliance that moves data to Azure Storage through a local share. It suits continuous ingestion rather than a one-time bulk load.

**Q3934.** What is the difference between Data Box and the Azure Import/Export service?
**A:** Data Box is a Microsoft-supplied device while Import/Export uses your own disks that you ship. Data Box is simpler and more predictable for most large transfers.

**Q3935.** What is AzCopy?
**A:** A command-line tool for high-performance online copy to and from Blob Storage and Azure Files, supporting Entra ID or SAS, resume and sync. It suits scripted bulk copies over adequate bandwidth.

**Q3936.** What is Azure File Sync?
**A:** A service that syncs Windows Server file shares with Azure Files, with optional cloud tiering that keeps only hot data local. It centralizes data in Azure while preserving local performance and SMB access.

**Q3937.** A company wants to retire branch file servers but keep fast local access to recent files. What should you design?
**A:** Azure Files with Azure File Sync and cloud tiering on a small local server per branch. Tiering keeps frequently used files cached and the full set in the cloud.

**Q3938.** How does Azure File Sync help migrate file servers with minimal downtime?
**A:** Sync the existing server to Azure Files first, cut users over later, and keep syncing during the transition. The final cutover only needs the last delta.

**Q3939.** Which tool is best for scheduled, orchestrated copy from many different data stores into Azure?
**A:** Azure Data Factory, which has connectors and pipeline scheduling. AzCopy and Data Box are for file or blob copy without transformation.

**Q3940.** A site has a 1 Gbps link shared with production and must move 400 TB in two months. What is a practical approach?
**A:** Use several Data Box devices for the bulk and AzCopy or Storage Mover for later changes. Bulk over a shared link would take longer and hurt production traffic.

## 6.6 Network Topology and Connectivity

**Q3941.** Why must VNet address spaces be planned to avoid overlap?
**A:** Overlapping ranges cannot be peered or routed to on-premises. Fixing it later usually means re-addressing or NAT workarounds.

**Q3942.** What is a hub-spoke network?
**A:** A central hub holds shared services such as firewall and gateways, and spokes hold workloads. It centralizes control and cost.

**Q3943.** Is VNet peering transitive?
**A:** No. Spoke-to-spoke traffic needs routes through a firewall or NVA in the hub, direct peering, or Virtual WAN.

**Q3944.** When do you choose Azure Virtual WAN over self-managed hub-spoke?
**A:** For many branches and regions needing managed transit routing. Self-managed hub-spoke gives more control for smaller estates.

**Q3945.** What is Azure Virtual Network Manager used for?
**A:** Centrally managing connectivity and security admin rules across many VNets and subscriptions.

**Q3946.** How do you connect VNets in different regions with low latency and no gateway?
**A:** Global VNet peering. VPN gateways add encryption overhead and throughput limits.

**Q3947.** What makes spoke VMs use a central firewall for outbound traffic?
**A:** A user-defined route sending 0.0.0.0/0 to the firewall private IP. Peering alone does not redirect traffic.

**Q3948.** What does Azure Route Server do?
**A:** It exchanges routes with NVAs using BGP, so you do not maintain route tables by hand.

**Q3949.** How should new workloads get outbound internet access now that default outbound access is being retired?
**A:** Use an explicit method such as NAT Gateway, a firewall or load balancer outbound rules.

**Q3950.** Which service solves SNAT port exhaustion for outbound connections?
**A:** Azure NAT Gateway. It provides a large shared pool of SNAT ports per subnet.


## 6.7 Hybrid Connectivity

**Q3951.** What is the difference between site-to-site and point-to-site VPN?
**A:** Site-to-site connects a whole network through a VPN device. Point-to-site connects individual client machines.

**Q3952.** When do you choose ExpressRoute over VPN?
**A:** For private, predictable and high-bandwidth connectivity that avoids the public internet. VPN is cheaper and quicker to set up.

**Q3953.** Is ExpressRoute traffic encrypted by default?
**A:** No, it is private but not encrypted. Add MACsec on ExpressRoute Direct or IPsec over ExpressRoute when encryption is required.

**Q3954.** How do you add low-cost backup for an ExpressRoute connection?
**A:** Configure a site-to-site VPN as failover. A second ExpressRoute circuit in another peering location gives higher resiliency at higher cost.

**Q3955.** How do you design ExpressRoute to survive a peering location outage?
**A:** Use two circuits in different peering locations. The two links in one circuit do not protect against losing the location.

**Q3956.** What does ExpressRoute Global Reach do?
**A:** It connects your on-premises sites to each other through Microsoft's network using their circuits.

**Q3957.** What does ExpressRoute FastPath do?
**A:** It sends data traffic directly to VMs, bypassing the gateway, to improve latency and throughput.

**Q3958.** How do you make a VPN gateway highly available in Azure?
**A:** Use a zone-redundant gateway SKU and active-active mode. Add redundant on-premises devices too.

**Q3959.** How do on-premises clients resolve private endpoint names in Azure?
**A:** Forward DNS queries to Azure DNS Private Resolver linked to the private DNS zones. Editing hosts files does not scale.


## 6.8 Network Security

**Q3960.** What is the difference between a private endpoint and a service endpoint?
**A:** A private endpoint gives a PaaS resource a private IP in your VNet and works from on-premises. A service endpoint keeps the public endpoint but restricts it to your subnet.

**Q3961.** A PaaS database must never be reachable from the internet. What do you recommend?
**A:** A private endpoint with public network access disabled. A firewall IP rule alone leaves the public endpoint exposed.

**Q3962.** What is an NSG?
**A:** A stateful list of allow and deny rules on a subnet or network interface, based on IP, port and protocol.

**Q3963.** What problem do application security groups solve?
**A:** They let NSG rules refer to groups of VMs by role instead of IP addresses.

**Q3964.** When do you need Azure Firewall rather than NSGs?
**A:** For central FQDN filtering, threat intelligence and logging across networks. NSGs do not filter by domain name.

**Q3965.** Which Azure Firewall tier adds TLS inspection and IDPS?
**A:** Premium.

**Q3966.** Where do you protect web apps against SQL injection and cross-site scripting?
**A:** A Web Application Firewall on Application Gateway or Front Door. NSGs and Azure Firewall network rules do not inspect for these.

**Q3967.** How do administrators reach VMs without public IPs or open RDP ports?
**A:** Azure Bastion. It provides RDP and SSH over TLS through the portal or native client.

**Q3968.** What does Azure DDoS Protection add beyond platform protection?
**A:** Adaptive tuning, attack telemetry, response support and cost protection for your public resources.

**Q3969.** How do you protect an origin so users cannot bypass Front Door?
**A:** Use Private Link to the origin with Premium, or restrict to the Front Door service tag and check the X-Azure-FDID header.

**Q3970.** What does zero trust mean for network design?
**A:** Verify explicitly, use least privilege and assume breach. Segment the network and do not trust traffic just because it is internal.


## 6.9 Load Balancing and Routing

**Q3971.** Which services are global and which are regional among Front Door, Traffic Manager, Application Gateway and Load Balancer?
**A:** Front Door and Traffic Manager are global. Application Gateway is regional, and Load Balancer is regional with an optional global tier.

**Q3972.** Which service load balances TCP and UDP inside a region?
**A:** Azure Load Balancer. Application Gateway only handles web protocols at layer 7 or TCP/TLS proxy scenarios.

**Q3973.** Which service routes by URL path within one region?
**A:** Application Gateway. Load Balancer cannot read URL paths.

**Q3974.** A global web app needs path-based routing, caching and TLS offload at the edge. What do you choose?
**A:** Azure Front Door.

**Q3975.** What is the Gateway Load Balancer for?
**A:** Transparently inserting third-party network virtual appliances into the traffic path.

**Q3976.** How do you balance traffic between app tiers without a public IP?
**A:** Use an internal Standard Load Balancer.


## 6.10 Network Performance and Monitoring

**Q3977.** What does accelerated networking do?
**A:** It bypasses the host virtual switch using SR-IOV, lowering latency and CPU use.

**Q3978.** How do you minimize latency between tightly coupled VMs?
**A:** Place them in a proximity placement group, accepting reduced zone spread.

**Q3979.** How do you reduce latency for static content for global users?
**A:** Cache it at the edge with Front Door. Adding VMs in one region does not shorten the distance.

**Q3980.** Which tool monitors reachability and latency between Azure and on-premises?
**A:** Connection Monitor in Network Watcher.

**Q3981.** Which tool shows why a packet to a VM is being blocked?
**A:** IP flow verify in Network Watcher.
