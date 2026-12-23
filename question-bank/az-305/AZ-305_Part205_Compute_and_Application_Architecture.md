# AZ-305 Part 205 — Compute and Application Architecture

**Covers:** VM sizing and purchasing, scale sets, App Service, Functions, containers and AKS, Batch, AVD, hybrid, workflow services, messaging, API and edge services, caching, deployment automation, cloud design patterns, Dapr, and Well-Architected trade-offs.

---

## 5.1 VM families, sizing, and purchasing options

**Q3654.** Which VM family suits a dev/test web server with low average CPU and occasional spikes?
**A:** The B-series burstable family. It accrues CPU credits while idle and spends them on spikes, so it is far cheaper than a D-series sized for peak; it is wrong for sustained high CPU because credits run out and performance is throttled.

**Q3655.** A relational database needs a high memory-to-vCPU ratio. Which VM family fits?
**A:** The E-series (memory optimized). D-series gives a balanced ratio and F-series is compute optimized, so both would make you over-buy vCPUs to get RAM.

**Q3656.** Which VM family fits batch processing and gaming servers that need a high CPU-to-memory ratio?
**A:** The F-series (compute optimized). It gives more vCPUs per GB of RAM than D or E, so you pay only for the CPU you need.

**Q3657.** Which VM family fits large NoSQL or data warehouse workloads needing high local disk throughput and IOPS?
**A:** The L-series (storage optimized). It provides high local NVMe throughput; a general D-series would force you to buy expensive premium disks to match.

**Q3658.** Which VM series is designed for GPU-based AI training or rendering?
**A:** The N-series (NC and ND for compute and AI, NV for visualization). Standard CPU families cannot accelerate these workloads.

**Q3659.** Which VM series targets tightly coupled HPC such as CFD or finite element analysis?
**A:** The H-series, which offers high-memory-bandwidth CPUs and InfiniBand networking. Without InfiniBand, MPI jobs spanning nodes are bottlenecked on network latency.

**Q3660.** What does the "a" or "p" in a size such as Dasv6 or Dpsv6 usually indicate?
**A:** "a" means AMD processors and "p" means Arm-based Azure Cobalt or Ampere processors. Arm sizes can cut cost for Linux and cloud-native workloads, but the application must be compiled for Arm64.

**Q3661.** What is the main benefit of an Azure Reservation for VMs?
**A:** A discount of up to roughly 70 percent or more versus pay-as-you-go in exchange for a one-year or three-year commitment to a specific VM size family and region. It suits steady, predictable workloads and is wrong for spiky or short-lived ones.

**Q3662.** How does an Azure savings plan for compute differ from a reservation?
**A:** A savings plan commits to an hourly spend and applies automatically across VM sizes, regions, and several services such as App Service Premium v3, Container Instances, and Functions Premium. A reservation gives a deeper discount for a narrower, fixed resource.

**Q3663.** The workload mix changes often between VM families and regions, but total compute spend is stable. Reservation or savings plan?
**A:** Savings plan for compute, because the hourly commitment follows usage across sizes and regions. A reservation would be left unused when you change family or region, unless you exchange it.

**Q3664.** What does Azure Hybrid Benefit let you do?
**A:** Apply existing Windows Server or SQL Server licenses that have Software Assurance or subscriptions, plus eligible RHEL and SUSE subscriptions, to Azure resources and pay only the base compute rate. It can be combined with reservations for the largest savings.

**Q3665.** When are Azure Spot VMs appropriate?
**A:** For interruptible, fault-tolerant work such as batch, CI agents, rendering, and stateless scale-out tiers. Azure can evict them with about 30 seconds of notice when it needs capacity, and there is no SLA, so they are wrong for a single production database.

**Q3666.** What two eviction policies exist for a Spot VM?
**A:** Stop and deallocate, which keeps disks (you pay for storage) and lets you restart later, or delete, which removes the VM and its disks. Choose delete for disposable workers to avoid orphaned storage cost.

**Q3667.** A requirement says "minimize cost for a nightly 6-hour data-processing job that can restart from checkpoints." What compute choice fits?
**A:** Spot VMs, ideally via Azure Batch or a scale set, with checkpointing so work resumes after eviction. Reservations would pay for 24 hours a day for a 6-hour need.

**Q3668.** How do you reduce cost of a dev/test VM that is only used during business hours?
**A:** Auto-shutdown or start/stop automation so the VM is deallocated outside hours; a deallocated VM incurs no compute charge, though disks still cost. Merely stopping the OS inside the guest keeps billing compute.

**Q3669.** What is a confidential VM and when would you choose one?
**A:** A VM, for example DCasv5 or ECasv5, that encrypts memory in use with hardware-based trusted execution (AMD SEV-SNP or Intel TDX). Choose it when requirements say data must be protected even from the host operator while being processed.

**Q3670.** What tool helps you right-size underutilized VMs?
**A:** Azure Advisor cost recommendations, which analyze CPU and memory utilization and suggest a smaller size or shutdown. Guessing from the portal size list ignores actual metrics.

## 5.2 Scale sets, placement, and dedicated hosts

**Q3671.** What is the recommended orchestration mode for new Virtual Machine Scale Sets?
**A:** Flexible orchestration. It supports mixing VM sizes, spreading across zones and fault domains, Spot and on-demand mixes, and managing instances as standard VMs, whereas Uniform is designed for identical instances only.

**Q3672.** When might Uniform orchestration still be chosen?
**A:** For large stateless fleets of identical instances that rely on Uniform-only features such as certain rolling upgrade policies and a single VM model. Flexible is the default recommendation for new deployments.

**Q3673.** How do you scale out a scale set automatically based on a metric?
**A:** Configure autoscale rules, for example average CPU above 70 percent adds instances, with a scale-in rule and a cooldown. Scheduled profiles handle predictable peaks and avoid reacting late.

**Q3674.** What is the difference between scale up and scale out?
**A:** Scale up resizes to a bigger instance, often with downtime and a ceiling; scale out adds instances behind a load balancer. Stateless web tiers should scale out for elasticity and resilience.

**Q3675.** What is a proximity placement group used for?
**A:** It places VMs physically close in one datacenter to minimize network latency between them, such as tightly coupled app and database tiers. The trade-off is a higher chance of allocation failures and reduced fault isolation.

**Q3676.** A latency-sensitive trading app needs sub-millisecond VM-to-VM latency within a zone. What do you add?
**A:** A proximity placement group together with accelerated networking. Spreading VMs across zones would add latency between tiers.

**Q3677.** What does an Azure Dedicated Host provide?
**A:** A physical server dedicated to your organization, giving hardware isolation, control over maintenance windows, and visibility of cores for licensing. Choose it for compliance mandating single-tenant hardware, not just for isolation that VM-isolated sizes already provide.

**Q3678.** What is an isolated VM size such as Standard_E64is_v3 for?
**A:** It consumes an entire physical host for a single customer without requiring you to manage a host group. Use it when you need hardware isolation but not the host-level control of Dedicated Host.

**Q3679.** How do you protect a workload against a single datacenter failure within a region?
**A:** Deploy instances across availability zones, using zone-redundant services or zonal VMs behind a zone-redundant load balancer. An availability set only protects against rack and host failures inside one datacenter.

**Q3680.** How does an availability set differ from availability zones?
**A:** An availability set spreads VMs across fault and update domains within one datacenter; zones are physically separate datacenters in a region with independent power, cooling, and network. Zones give higher SLA, 99.99 percent versus 99.95 percent for availability sets.

**Q3681.** What is automatic instance repair in a scale set?
**A:** A feature that replaces instances reported unhealthy by the Application Health extension or a load balancer probe. It keeps a fleet self-healing without manual intervention.

**Q3682.** How can a scale set roll out a new image with minimal downtime?
**A:** Use a rolling upgrade policy with batch size and health thresholds, ideally with Azure Compute Gallery image versions. Upgrading all instances at once risks an outage if the new image is faulty.

**Q3683.** What is Azure Compute Gallery used for?
**A:** Storing and versioning custom VM images and replicating them across regions and subscriptions with RBAC sharing. It supports consistent, repeatable scale set builds, usually produced by Azure VM Image Builder.

## 5.3 App Service and Azure Functions

**Q3684.** What is an App Service plan?
**A:** The compute (region, OS, size, instance count) that hosts one or more web apps, APIs, or functions. All apps in a plan share its resources, so a noisy app can affect the others.

**Q3685.** Which App Service tier is the minimum for deployment slots and autoscale?
**A:** Standard. Free, Shared, and Basic do not support slots or autoscale, so a production blue-green requirement rules them out.

**Q3686.** A compliance requirement demands single-tenant App Service with full network isolation and an internal load balancer. What do you choose?
**A:** App Service Environment v3 (Isolated v2 plan), deployed into your virtual network. Multi-tenant App Service with VNet integration still runs on shared front ends.

**Q3687.** What is the difference between VNet integration and a private endpoint for App Service?
**A:** VNet integration controls outbound traffic from the app into a virtual network; a private endpoint gives the app a private IP for inbound traffic. Secure designs often use both.

**Q3688.** How do you run multiple small, low-traffic apps cost-effectively on App Service?
**A:** Place them in one shared plan so they split the instance cost. Separate plans would pay for idle capacity per app, but remember they share resources.

**Q3689.** Which Functions hosting plan scales to zero, bills per execution, and is the classic default?
**A:** Consumption. It has cold starts, a default 5 minute timeout (10 maximum), and no virtual network integration, so it is wrong for private networking needs.

**Q3690.** What is Flex Consumption in Azure Functions?
**A:** A serverless plan that scales to zero but supports virtual network integration, configurable always-ready instances, per-function scaling, and choice of instance memory size. It is the recommended serverless plan for new apps needing private network access with fast scale.

**Q3691.** A function must call a database over a private endpoint and avoid cold starts. Which plans qualify?
**A:** Premium (prewarmed instances) or Flex Consumption with always-ready instances; both support VNet integration. The classic Consumption plan cannot integrate with a virtual network.

**Q3692.** When would you choose the Functions Dedicated (App Service) plan?
**A:** When you already have underused App Service capacity or need predictable fixed cost with Always On, including long-running work. Plain Consumption would be cheaper only if idle time is large.

**Q3693.** What is the maximum guaranteed timeout concern for Premium plan functions?
**A:** Premium has a default of 30 minutes but can be set to unbounded, though HTTP-triggered requests still time out around 230 seconds at the load balancer. For long work, return 202 and use Durable Functions or a queue.

**Q3694.** Why do HTTP-triggered functions that run for many minutes fail even with a long functionTimeout?
**A:** The Azure load balancer closes idle HTTP connections after about 230 seconds. Use the async HTTP API pattern with Durable Functions or offload to a queue.

**Q3695.** What are Durable Functions used for?
**A:** Writing stateful workflows in code, with an orchestrator that calls activity functions and checkpoints its progress. Patterns include function chaining, fan-out/fan-in, async HTTP APIs, monitor, and human interaction.

**Q3696.** Why must Durable orchestrator code be deterministic?
**A:** The orchestrator replays from its history to rebuild state, so non-deterministic calls like DateTime.Now, random values, or direct I/O produce different results on replay. Do such work in activity functions or use the context's deterministic APIs.

**Q3697.** Which Durable Functions pattern fits "process 500 files in parallel, then aggregate results"?
**A:** Fan-out/fan-in. The orchestrator starts many activity functions in parallel and waits for all to finish before aggregating.

**Q3698.** A workflow needs to wait up to 3 days for a human approval and then time out. What fits?
**A:** Durable Functions human interaction pattern using external events with a durable timer, or a Logic Apps approval connector for low-code. Polling in a timer function wastes executions and is complex to manage.

**Q3699.** How should a function authenticate to Azure Storage and Key Vault without secrets in app settings?
**A:** Use a managed identity with RBAC roles and identity-based connections. Connection strings in settings must be rotated and can leak.

**Q3700.** How do you guard a downstream API from being overwhelmed by a queue-triggered function that scales out?
**A:** Limit concurrency with host.json settings (maxConcurrentCalls) or the Flex Consumption per-function concurrency and maximum instance count. Unbounded scale-out of the consumer would amplify load onto the backend.

**Q3701.** What are the main deployment mechanisms for zero-downtime releases on App Service?
**A:** Deployment slots with a warm-up and swap, so staging is validated and swapped into production in place. Redeploying straight to production causes restarts and a window of errors.

**Q3702.** What are sticky (slot) settings?
**A:** App settings or connection strings marked to stay with a slot during a swap, such as a staging database connection. Without them, settings move with the code and staging config can reach production.

**Q3703.** How can slots support a canary release?
**A:** Use traffic routing to send a percentage of production traffic to the staging slot, then swap once metrics look healthy. It limits blast radius compared to a full swap.

## 5.4 Containers, AKS, and Container Registry

**Q3704.** Which service runs containerized microservices serverlessly with scale-to-zero, KEDA scaling, and Dapr, without managing Kubernetes?
**A:** Azure Container Apps. It hides the Kubernetes control plane, whereas AKS gives you full cluster control and the operational burden that comes with it.

**Q3705.** When is AKS the better choice than Container Apps?
**A:** When you need direct Kubernetes API access, custom operators or CRDs, specific networking or service mesh control, daemonsets, or portability of existing Kubernetes manifests. Container Apps does not expose the Kubernetes API.

**Q3706.** When is Azure Container Instances the right choice?
**A:** For short-lived, simple container groups such as burst tasks, build jobs, or quick tests that need no orchestration or autoscale. It lacks built-in scale-out, rolling updates, and service discovery for full microservices.

**Q3707.** A team wants to run a single containerized web app with built-in TLS, custom domain, and slots, with no orchestration knowledge. What fits?
**A:** App Service for Containers (Web App for Containers). It is simplest for one container app, but it is less flexible than Container Apps for many interconnected services.

**Q3708.** What are Container Apps workload profiles?
**A:** Options that choose between the serverless Consumption profile and dedicated profiles with specific VM sizes, including GPU. Use dedicated profiles for predictable, higher-resource workloads and consistent pricing.

**Q3709.** What are revisions in Azure Container Apps?
**A:** Immutable snapshots of a container app version. You can split traffic between revisions by percentage to do blue-green or canary releases.

**Q3710.** What are Container Apps jobs?
**A:** Run-to-completion workloads triggered manually, on a schedule, or by events. They fit batch and queue-driven processing where a long-running app would waste resources.

**Q3711.** How does Container Apps scale on a Service Bus queue depth?
**A:** Add a KEDA-based scale rule for Service Bus with a message count threshold, and the app can scale from zero to N replicas. CPU-based scaling reacts only after work is already being processed.

**Q3712.** What is the difference between system and user node pools in AKS?
**A:** System pools host critical pods such as CoreDNS and metrics-server and should have at least a few nodes across zones; user pools host application workloads and can scale to zero. Mixing everything in one pool risks starving system components.

**Q3713.** How do you run GPU or Spot workloads in AKS without affecting regular pods?
**A:** Create a dedicated node pool with taints, and add tolerations plus node selectors to only the pods that belong there. Without taints, ordinary pods could land on expensive or evictable nodes.

**Q3714.** Which AKS network model is recommended for most new clusters needing IP address efficiency at large scale?
**A:** Azure CNI Overlay. Pods get IPs from a private overlay CIDR, so you consume only node IPs from the VNet; classic Azure CNI uses a VNet IP per pod and exhausts subnets quickly.

**Q3715.** When would you still choose Azure CNI with node subnet or pod subnet instead of Overlay?
**A:** When pods must be directly addressable from the VNet or on-premises without NAT, or you need certain features requiring VNet-routable pod IPs. The cost is much heavier IP planning.

**Q3716.** What is the status of kubenet in AKS?
**A:** Kubenet is on a retirement path (announced for 2028), so new designs should use Azure CNI Overlay. Kubenet also requires user-defined routes and limits scale.

**Q3717.** What does Azure CNI powered by Cilium add?
**A:** An eBPF-based dataplane with high-performance network policy enforcement and observability. Choose it when you need L3/L4 and FQDN policies at scale.

**Q3718.** Which options exist for ingress to AKS?
**A:** The managed application routing add-on (NGINX-based), Application Gateway for Containers, Application Gateway Ingress Controller, and self-managed controllers. Application Gateway for Containers is the newer L7 option with the Gateway API and WAF.

**Q3719.** What replaces Microsoft Entra pod-managed identity in AKS?
**A:** Microsoft Entra Workload ID, which uses a service account token, the cluster's OIDC issuer, and a federated credential on a managed identity. Pods then get tokens for Azure resources with no secrets stored.

**Q3720.** How do you let AKS pods read Key Vault secrets securely?
**A:** Use the Azure Key Vault provider for the Secrets Store CSI driver together with Workload ID. Kubernetes Secrets are only base64-encoded and widely readable inside the cluster.

**Q3721.** What are the three layers of AKS autoscaling?
**A:** The Horizontal Pod Autoscaler (pods by metric), KEDA (event-driven pod scaling), and the cluster autoscaler or node auto-provisioning (nodes). Scaling pods without node capacity leaves pods Pending.

**Q3722.** What is AKS Automatic?
**A:** A managed AKS experience with opinionated defaults for networking, node management, autoscaling, security, and monitoring. It reduces operational overhead compared to Standard mode, but gives fewer configuration choices.

**Q3723.** How do you make an AKS API server not reachable from the internet?
**A:** Use a private cluster (API server behind a private endpoint) or API Server VNet Integration. Authorized IP ranges only restrict a public endpoint rather than removing it.

**Q3724.** What does the AKS Standard tier offer beyond the Free tier?
**A:** A financially backed uptime SLA for the control plane (higher with availability zones) and support for larger clusters. Production clusters should use Standard tier.

**Q3725.** How do you upgrade AKS nodes with minimal disruption?
**A:** Use surge upgrades with pod disruption budgets, multiple replicas, and zone spread, and consider auto-upgrade channels and planned maintenance windows. Without PDBs, a drain can evict all replicas of a service at once.

**Q3726.** What is Azure Container Registry's Premium tier needed for?
**A:** Geo-replication, private endpoints, zone redundancy, customer-managed keys, and higher throughput. Basic and Standard lack geo-replication and private link.

**Q3727.** How should AKS authenticate to ACR to pull images?
**A:** Attach ACR to the cluster so the kubelet managed identity gets the AcrPull role. Admin user credentials and shared passwords are poor practice.

**Q3728.** A global AKS footprint in three regions needs fast image pulls and resilience if one region is down. What ACR feature helps?
**A:** Geo-replication in Premium, which gives a single registry name with regional replicas. A single-region registry causes cross-region pulls and a single point of failure.

**Q3729.** What do ACR Tasks provide?
**A:** Cloud-based image builds and automated rebuilds on source commits or base image updates. They help keep images patched without a build server.

**Q3730.** Which Azure Spring Apps note appears in design questions?
**A:** Azure Spring Apps is being retired (by March 2028 for all plans), so new designs should target Container Apps, AKS, or App Service. Do not propose it for new workloads.

## 5.5 Batch, HPC, Virtual Desktop, and hybrid

**Q3731.** Which service runs large-scale parallel or HPC batch jobs without you managing a scheduler or cluster?
**A:** Azure Batch, which manages pools of VMs, job scheduling, and task retry. Running your own scheduler on VMs adds undifferentiated operations work.

**Q3732.** What are the core Azure Batch concepts?
**A:** An account contains pools of compute nodes, jobs submitted to a pool, and tasks within each job. Autoscale formulas can resize the pool as the queue grows.

**Q3733.** How do you cut Azure Batch cost for interruptible work?
**A:** Use Spot VMs in the pool, often mixed with a small number of dedicated nodes, and let Batch requeue evicted tasks. Low-priority VMs in Batch have been retired in favor of Spot.

**Q3734.** When would you use Azure CycleCloud?
**A:** To run familiar HPC schedulers such as Slurm, PBS, or LSF on Azure with elastic clusters. Choose Batch for cloud-native job scheduling and CycleCloud when users depend on an existing scheduler.

**Q3735.** What storage suits HPC workloads needing very high parallel throughput?
**A:** Azure Managed Lustre or Azure NetApp Files, depending on the file system need. Standard Blob or Files shares usually cannot meet the IOPS and latency of tightly coupled jobs.

**Q3736.** What is Azure Virtual Desktop?
**A:** A cloud desktop and app virtualization service supporting multi-session Windows 11 Enterprise, which is unique to Azure. Multi-session lets many users share a VM and reduces cost versus a VM per user.

**Q3737.** Pooled or personal host pool for task workers using the same apps?
**A:** Pooled, because users share multi-session hosts and cost per user is low. Personal host pools assign one VM per user, which suits developers needing admin rights or persistent customization.

**Q3738.** How are user profiles handled in pooled AVD so users keep settings across sessions?
**A:** FSLogix profile containers stored on Azure Files or Azure NetApp Files. Local profiles on a session host disappear when users land on a different host.

**Q3739.** How do you reduce AVD cost outside business hours?
**A:** Use scaling plans (autoscale) to power off or deallocate session hosts on a schedule and ramp up with demand. Leaving all hosts running 24x7 wastes compute.

**Q3740.** Which identity options can AVD session hosts use?
**A:** Active Directory Domain Services joined, Microsoft Entra joined, or hybrid joined. Entra-joined hosts suit cloud-only organizations, while apps needing Kerberos to on-premises resources often still need AD.

**Q3741.** How can AVD users get secure access without exposing RDP publicly?
**A:** AVD uses reverse connect over outbound HTTPS, so no inbound ports are needed on session hosts. Opening RDP 3389 to the internet is both unnecessary and unsafe.

**Q3742.** What is the difference between AVD and Windows 365?
**A:** AVD is a platform you design and manage (host pools, scaling), while Windows 365 provides a fixed-price, per-user Cloud PC as a SaaS-like service. Choose Windows 365 for simplicity and predictable cost.

**Q3743.** What is Azure Local?
**A:** Microsoft's hybrid infrastructure platform (formerly Azure Stack HCI) that runs VMs, AKS, and AVD on validated on-premises hardware, managed through Azure Arc. Choose it when workloads must stay on premises for latency, data residency, or connectivity reasons.

**Q3744.** What does Azure Arc do?
**A:** It projects non-Azure servers, Kubernetes clusters, and data services into Azure Resource Manager so you can apply Azure Policy, RBAC, Defender, and Monitor consistently. It does not move the workload to Azure.

**Q3745.** Which Arc capability lets you run Azure data services such as SQL Managed Instance on your own Kubernetes?
**A:** Azure Arc-enabled data services. It gives cloud-style management and updates for on-premises data platforms.

**Q3746.** What is the difference between Azure Local and Azure Stack Hub?
**A:** Azure Local is HCI infrastructure for VMs and Kubernetes managed from Azure, while Azure Stack Hub delivers a set of Azure-consistent services (including some PaaS) on integrated systems. Hub is for fully disconnected or Azure-service-consistent on-premises needs.

**Q3747.** A company wants to apply Azure Policy and Defender for Cloud to servers in AWS and on premises. What enables this?
**A:** Install the Azure Connected Machine agent to onboard them as Arc-enabled servers. Migrating the servers first is not needed for governance.

**Q3748.** How can you run APIs managed by API Management on premises or in other clouds?
**A:** Deploy the API Management self-hosted gateway as a container (Docker, Kubernetes, or Arc extension), still managed from the cloud instance. It keeps traffic local while giving a single control plane.

## 5.6 Workflow and integration services

**Q3749.** Logic Apps, Functions, or Power Automate for a developer-owned integration with hundreds of SaaS connectors and B2B protocols?
**A:** Logic Apps, which is low-code with 1,000+ connectors, enterprise integration features, and source-controlled deployment. Functions require writing connector code, and Power Automate targets business users.

**Q3750.** When do you choose Azure Functions over Logic Apps?
**A:** For custom code, complex logic, fine-grained performance control, and compute-heavy processing. Logic Apps is better when orchestration of many connectors matters more than custom code.

**Q3751.** When is Power Automate the right choice?
**A:** For citizen-developer productivity automation inside Microsoft 365 and Dynamics, such as approvals and notifications. It is not for IT-managed, CI/CD-deployed enterprise integrations.

**Q3752.** What is the difference between Logic Apps Consumption and Standard?
**A:** Consumption is multi-tenant and pay-per-action, while Standard runs on single-tenant App Service-style hosting with multiple workflows per app, VNet integration, and local development. Standard fits private network and predictable high-volume needs.

**Q3753.** How can Logic Apps and Functions work together?
**A:** A workflow can call a function for custom logic, and a function can trigger a workflow via HTTP. This mix keeps orchestration declarative and custom code testable.

## 5.7 Messaging and event-driven architecture

**Q3754.** Which service fits ordered, transactional enterprise messaging with dead-lettering and duplicate detection?
**A:** Azure Service Bus. Sessions give FIFO per session, and transactions, duplicate detection, and dead-letter queues are built in; Storage queues offer none of these guarantees.

**Q3755.** When is Azure Queue Storage the better choice than Service Bus?
**A:** For simple, very large, low-cost queues (over 80 GB) with a basic REST API and no need for ordering, topics, or transactions. It is wrong when you need FIFO, pub/sub, or poison-message handling features.

**Q3756.** What does a Service Bus topic with subscriptions provide?
**A:** Publish/subscribe fan-out where each subscription gets its own copy of the message and can filter with rules. A queue delivers each message to only one consumer group.

**Q3757.** How do you guarantee in-order processing of messages per customer in Service Bus?
**A:** Enable sessions and set the SessionId to the customer ID. Competing consumers then each lock a session, preserving order within it while scaling across sessions.

**Q3758.** What happens to a Service Bus message that exceeds max delivery count?
**A:** It moves to the dead-letter queue for inspection and reprocessing. Monitor the DLQ so poison messages do not block or silently vanish.

**Q3759.** Which Service Bus tier is needed for private endpoints, large messages up to 100 MB, and dedicated capacity?
**A:** Premium. Standard is shared multi-tenant with lower message size limits and no private link.

**Q3760.** How can Service Bus support regional disaster recovery?
**A:** Premium supports Geo-Disaster Recovery (metadata) and Geo-Replication (data replication) with a failover alias. Standard tier has no such options.

**Q3761.** Which service fits reacting to discrete events such as "blob created" or "resource deployed"?
**A:** Azure Event Grid, a push-based event routing service with filtering and retry. It is for events (something happened), not for high-volume streams.

**Q3762.** Which service fits ingesting millions of telemetry events per second for stream processing?
**A:** Azure Event Hubs. Partitions and consumer groups let multiple readers process the stream; Event Grid and Service Bus are not built for that throughput.

**Q3763.** What does Event Hubs Capture do?
**A:** Automatically writes streaming data to Blob Storage or Data Lake in Avro or Parquet format for batch analytics. It removes the need to write a custom archiver.

**Q3764.** An existing Kafka application must move to Azure with minimal code change. What do you use?
**A:** Event Hubs with its Kafka-compatible endpoint, available in Standard and above. Only configuration (bootstrap server and auth) changes, not application code.

**Q3765.** What is the difference between message and event semantics?
**A:** A message carries data intended for a specific consumer that must process it (commands), while an event is a notification of a fact that subscribers may react to. Use Service Bus for messages and Event Grid for events.

**Q3766.** How does Event Grid handle failed deliveries?
**A:** It retries with exponential backoff for up to a configured time and attempts, then optionally dead-letters to a storage account. Always configure a dead-letter destination for critical subscriptions.

**Q3767.** Which Event Grid capability supports IoT-style publish/subscribe with MQTT?
**A:** The Event Grid namespace MQTT broker. It handles device messages with topics and routes them to Azure services.

**Q3768.** Why use the Event Hubs partition key?
**A:** Events with the same key land in the same partition, preserving order for that key. Ordering across partitions is not guaranteed.

**Q3769.** What is the "event-carried state transfer" benefit in event-driven design?
**A:** Events contain enough data for consumers to act without calling back the producer, reducing coupling and runtime dependency. The cost is larger events and eventual consistency.

**Q3770.** Why is eventual consistency often accepted in event-driven systems?
**A:** Asynchronous messaging decouples services for availability and scale, but data across services converges later. Choose it where the business tolerates short delays, not for operations demanding immediate strong consistency.

## 5.8 API Management, Application Gateway, and Front Door

**Q3771.** What are the main functions of Azure API Management?
**A:** A gateway, management plane, and developer portal that publish, secure, throttle, transform, and monitor APIs. Use it for API products, versioning, and policy enforcement rather than raw load balancing.

**Q3772.** Which API Management tier is intended for serverless, pay-per-call, scale-to-zero consumption?
**A:** Consumption. It lacks some features such as self-hosted gateway and VNet injection, so it is not for every enterprise scenario.

**Q3773.** Which API Management tier supports multi-region deployment and availability zones in the classic tier family?
**A:** Premium. Developer is non-production with no SLA, and Basic and Standard cannot span regions.

**Q3774.** What do the v2 tiers of API Management (Basic v2, Standard v2, Premium v2) offer?
**A:** Faster provisioning and scaling, with simplified VNet integration and private connectivity options, on a newer platform. Check feature parity such as self-hosted gateway before choosing them for hybrid needs.

**Q3775.** Which policy limits the call rate per subscription key?
**A:** rate-limit or rate-limit-by-key (and quota for longer-term caps). Putting throttling code inside every backend duplicates effort.

**Q3776.** Which API Management policy validates Microsoft Entra access tokens?
**A:** validate-jwt (or validate-azure-ad-token). It rejects unauthenticated calls at the gateway before they reach the backend.

**Q3777.** How do you cache API responses in APIM to reduce backend load?
**A:** Use cache-lookup and cache-store policies, optionally with an external Redis cache for scale-out. Without caching, repeated identical calls hit the backend.

**Q3778.** What is an API Management workspace?
**A:** A logical container that lets separate teams manage their own APIs with delegated permissions inside a shared instance. It supports federated governance without one instance per team.

**Q3779.** How can APIM protect and govern Azure OpenAI or other LLM endpoints?
**A:** Use gateway AI policies such as token limits, semantic caching, and backend load balancing with circuit breaker across model deployments. It centralizes quota and monitoring for many consumers.

**Q3780.** How should API Management connect to private backends in a virtual network?
**A:** Use VNet injection (Developer and Premium classic tiers) or the v2 integration options, in internal or external mode. A public gateway with IP allow lists is weaker.

**Q3781.** What is Application Gateway?
**A:** A regional Layer 7 load balancer with URL path routing, multi-site hosting, TLS termination, autoscaling, zone redundancy, and optional WAF. It is regional only, unlike Front Door.

**Q3782.** Which service gives global HTTP load balancing, anycast entry, CDN caching, and WAF for a multi-region web app?
**A:** Azure Front Door (Standard or Premium). Application Gateway is limited to one region, and Traffic Manager is DNS-based without proxying or caching.

**Q3783.** When do you pick Front Door Premium over Standard?
**A:** When you need Private Link connections to origins, managed bot protection rules, and enhanced security analytics. Standard is enough for public origins with basic WAF.

**Q3784.** How do you design a multi-region app with regional internal origins and one global entry?
**A:** Front Door at the edge, routing to regional Application Gateways or internal load balancers via Private Link. The pair gives global routing plus regional L7 controls.

**Q3785.** How does Traffic Manager differ from Front Door?
**A:** Traffic Manager is DNS-based routing for any protocol and does not see or proxy traffic, so failover waits for DNS TTL. Front Door proxies HTTP(S) and fails over within seconds.

**Q3786.** How does Azure Load Balancer differ from Application Gateway?
**A:** Load Balancer is Layer 4 (TCP/UDP) and cannot route on URL or host, while Application Gateway is Layer 7. Use Load Balancer for non-HTTP traffic or when raw throughput matters.

**Q3787.** How do you stop SQL injection and cross-site scripting attacks against a web app?
**A:** Enable WAF with the OWASP-based Default Rule Set on Application Gateway or Front Door, starting in detection mode then moving to prevention. NSGs cannot inspect HTTP payloads.

**Q3788.** What is the recommended WAF rollout approach to avoid blocking legitimate traffic?
**A:** Start in detection mode, review logs, add exclusions or custom rules, then switch to prevention. Going straight to prevention risks false positives.

**Q3789.** What is Application Gateway for Containers?
**A:** A Kubernetes-native Layer 7 load balancer that implements Gateway API and Ingress, with WAF support and near real-time updates. It is the evolution of AGIC for AKS.

## 5.9 Caching and App Configuration

**Q3790.** Which service replaces Azure Cache for Redis for new designs?
**A:** Azure Managed Redis, built on Redis Enterprise, with memory-optimized, balanced, compute-optimized, and flash-optimized options. Azure Cache for Redis tiers are on a retirement path, so avoid choosing them for new workloads.

**Q3791.** Which Azure Managed Redis features are unavailable in basic open-source Redis tiers?
**A:** Redis modules such as search and JSON, active geo-replication, and higher availability options. Choose it when global write-anywhere caching or search over cache data is required.

**Q3792.** What is the cache-aside pattern?
**A:** The app checks the cache first, loads from the database on a miss, then populates the cache with a TTL. It keeps the cache lazily filled but can serve stale data, so set expirations and invalidate on writes.

**Q3793.** What is the main risk of caching data that changes frequently?
**A:** Stale reads and inconsistency. Use short TTLs, explicit invalidation, or skip caching for data that must always be current.

**Q3794.** How do you reduce load on an origin for static web content globally?
**A:** Cache at the edge with Front Door (or CDN) using caching rules and compression. Scaling up the origin treats the symptom rather than serving from near the user.

**Q3795.** How can Redis be used for session state in a scale-out web app?
**A:** Store sessions in Redis so any instance can serve any user. In-process sessions with sticky affinity break on scale-in or instance failure.

**Q3796.** What is Azure App Configuration for?
**A:** Centralized storage of application settings and feature flags, separate from code, with labels, snapshots, and change notifications. It differs from Key Vault, which is for secrets.

**Q3797.** How should an app use secrets with App Configuration?
**A:** Store a Key Vault reference in App Configuration so the secret stays in Key Vault with its access policy, and the app resolves it at runtime with a managed identity. Putting secret values directly in App Configuration weakens secret governance.

**Q3798.** How does an app pick up config changes without restart?
**A:** Use the App Configuration provider with dynamic refresh and a sentinel key; updating the sentinel triggers a reload. Polling all keys individually is wasteful.

**Q3799.** How do feature flags support progressive delivery?
**A:** Flags with targeting or percentage filters toggle features for specific users or rollout percentages without redeploying. They decouple deployment from release and allow instant rollback by turning the flag off.

## 5.10 Deployment automation and release strategies

**Q3800.** Bicep or ARM JSON for new Azure-only infrastructure as code?
**A:** Bicep. It compiles to ARM, has concise syntax, modules, and first-day support for new resource types; hand-written ARM JSON is verbose and harder to maintain.

**Q3801.** When is Terraform preferable to Bicep?
**A:** When you manage multiple clouds or SaaS providers with one workflow or the team already standardizes on it. It adds state file management that Bicep, which is stateless, does not require.

**Q3802.** What does the what-if operation do?
**A:** It previews which resources a Bicep or ARM deployment would create, modify, or delete before applying. Use it in pipelines as a review gate.

**Q3803.** What is the difference between incremental and complete deployment mode?
**A:** Incremental adds or updates resources and leaves others untouched; complete deletes resources in the resource group not in the template. Complete mode is risky if the template is partial.

**Q3804.** What are Template Specs?
**A:** ARM or Bicep templates stored as an Azure resource with versioning and RBAC, so teams can deploy approved templates without file access to the source. They suit sharing standard building blocks within a tenant.

**Q3805.** How do Bicep modules in a private registry help governance?
**A:** They publish versioned reusable modules to Azure Container Registry for consumption across teams. Azure Verified Modules provide Microsoft-supported, well-architected modules.

**Q3806.** What do deployment stacks add?
**A:** They manage a set of resources as a single unit, so removing a resource from the template can delete it, and deny settings can block unauthorized changes. Regular deployments cannot clean up or protect resources they created.

**Q3807.** How do you stop manual portal changes to resources deployed by a stack?
**A:** Set deny settings on the stack (such as DenyDelete or DenyWriteAndDelete) with excluded principals as needed. RBAC alone would still allow owners to change them.

**Q3808.** How should a GitHub Actions workflow authenticate to Azure without storing a client secret?
**A:** Use OpenID Connect with workload identity federation on a Microsoft Entra app or managed identity. Stored secrets expire and can leak.

**Q3809.** How do you require manual approval before production deployment in Azure DevOps?
**A:** Use environments with approvals and checks on the production environment in a multi-stage YAML pipeline. GitHub offers equivalent environment protection rules.

**Q3810.** What is blue-green deployment?
**A:** Two identical environments where traffic is switched from the live one to the new version once it is validated. It gives near-instant rollback at the cost of running double capacity during the switch.

**Q3811.** What is a canary release?
**A:** Sending a small percentage of users to the new version, watching health metrics, and gradually increasing. It limits blast radius, and is implemented with slot traffic routing, Container Apps revisions, Front Door weights, or Flagger on AKS.

**Q3812.** What is a rolling deployment?
**A:** Updating instances in batches while others serve traffic, so capacity stays up and no extra environment is required. Rollback is slower than blue-green, and mixed versions run simultaneously.

**Q3813.** When is a database schema change a risk for blue-green?
**A:** When both versions share one database, so schema must be backward compatible. Use the expand and contract approach so old and new code both work during the swap.

**Q3814.** How do you detect infrastructure drift from IaC?
**A:** Run what-if or terraform plan on a schedule, enforce through Azure Policy and deployment stack deny settings, and avoid portal edits. Without these, manual changes silently diverge from code.

**Q3815.** What is Azure Deployment Environments?
**A:** A service for developers to self-service create project environments from approved IaC templates governed by platform teams. It supports platform engineering with guardrails and cost controls.

## 5.11 Cloud design patterns

**Q3816.** What is the retry pattern?
**A:** Automatically retry transient failures with exponential backoff and jitter. It is correct only for idempotent operations and transient errors; blind retries on permanent failures amplify load.

**Q3817.** What is the circuit breaker pattern?
**A:** A proxy tracks failures and opens the circuit to fail fast for a period, then half-opens to test recovery. It prevents a failing dependency from exhausting threads and cascading failure.

**Q3818.** How do retry and circuit breaker work together?
**A:** Retry handles brief transient faults, while the circuit breaker stops retries when the fault looks persistent. Retries without a breaker can overload a struggling service.

**Q3819.** What is the bulkhead pattern?
**A:** Isolate resources such as thread pools, connection pools, or instances per consumer or dependency so one failure cannot drain everything. It is named after ship compartments.

**Q3820.** What is the queue-based load leveling pattern?
**A:** Put a queue between producers and a consumer to absorb bursts so the consumer processes at its steady rate. It protects a backend from spikes and lets you scale consumers on queue length.

**Q3821.** What is the competing consumers pattern?
**A:** Multiple consumers read from the same queue so work is processed in parallel and survives consumer failure. Messages must be processed independently, as order is not guaranteed without sessions.

**Q3822.** What is the priority queue pattern?
**A:** Process higher-priority messages first by using separate queues per priority or a prioritized subscription. Mixing urgent and bulk work in one queue delays urgent items.

**Q3823.** What is the claim check pattern?
**A:** Store a large payload in blob storage and send only a reference through the message bus. It avoids message size limits and reduces bus cost.

**Q3824.** What is the CQRS pattern?
**A:** Command Query Responsibility Segregation separates write models from read models so each can be optimized and scaled independently. It adds complexity and eventual consistency, so use it only where read and write workloads differ markedly.

**Q3825.** How is event sourcing related to CQRS?
**A:** Event sourcing stores every state change as an immutable event and rebuilds state by replay; it often feeds read models in CQRS. They are independent patterns and do not have to be used together.

**Q3826.** What is the saga pattern?
**A:** A sequence of local transactions across services, each with a compensating action to undo it if a later step fails. It replaces distributed two-phase commit, which microservices databases cannot do.

**Q3827.** Orchestration or choreography for sagas?
**A:** Orchestration uses a central coordinator (such as Durable Functions or a workflow engine) and is easier to follow and monitor; choreography uses events between services and has less coupling but is harder to trace. Prefer orchestration as the number of steps grows.

**Q3828.** What is the compensating transaction pattern?
**A:** Undo the effects of earlier steps with explicit reversal operations when a multi-step process fails. Compensations must be idempotent because they can be retried.

**Q3829.** What is the strangler fig pattern?
**A:** Incrementally replace parts of a legacy system by routing selected requests to new services through a facade, until the old system can be retired. It avoids a risky big-bang rewrite.

**Q3830.** What is the anti-corruption layer pattern?
**A:** A translation layer between a new system and a legacy one so the legacy model does not leak into the new design. It protects domain integrity during migration.

**Q3831.** What is the sidecar pattern?
**A:** Deploy a helper container alongside the main app in the same pod or host to provide cross-cutting capabilities like logging, proxying, or Dapr. It keeps the app language-agnostic but adds resource overhead per instance.

**Q3832.** What is the ambassador pattern?
**A:** A helper proxy acts on behalf of the client for outbound calls, handling retry, monitoring, and routing. It offloads connectivity logic from the app.

**Q3833.** What is the gateway aggregation pattern?
**A:** A gateway combines several backend calls into one response to the client. It reduces chattiness for mobile or remote clients.

**Q3834.** What is the backends for frontends pattern?
**A:** Separate backend APIs tailored to each client type, such as mobile and web. It avoids one generic API that serves every client poorly.

**Q3835.** What is the throttling pattern?
**A:** Limit resource consumption by clients or operations, returning 429 when limits are exceeded. It maintains service quality for all users and protects from noisy neighbors.

**Q3836.** What is the rate limiting versus load shedding difference?
**A:** Rate limiting enforces per-client quotas, while load shedding drops lower-priority work when the whole system is overloaded. Both protect availability but for different causes.

**Q3837.** What is the health endpoint monitoring pattern?
**A:** Expose endpoints that report the health of the app and dependencies so probes can route traffic away or restart unhealthy instances. Keep liveness light and readiness meaningful.

**Q3838.** What is the leader election pattern?
**A:** Instances coordinate so one acts as leader for work that must run once, using a lease such as a blob lease. It prevents duplicate execution among scaled-out instances.

**Q3839.** What is the idempotent consumer pattern?
**A:** Make message handling safe to repeat, such as by tracking processed message IDs. It is essential because queues usually provide at-least-once delivery.

**Q3840.** What is the transactional outbox pattern?
**A:** Write the business change and the outgoing message to the same database transaction, then a relay publishes the message. It avoids the dual-write problem where the database commits but the message is lost.

**Q3841.** What is the pipes and filters pattern?
**A:** Decompose processing into independent steps connected by queues or streams so each can scale and be reused. It suits staged data processing.

**Q3842.** What is the scheduler agent supervisor pattern?
**A:** A coordinator dispatches steps to agents and a supervisor monitors and recovers failed steps. Durable Functions and workflow engines implement it for you.

**Q3843.** What is the valet key pattern?
**A:** Give clients a limited, time-bound token such as a SAS to access a resource directly, rather than proxying data through your app. It offloads bandwidth and avoids sharing full keys.

**Q3844.** What is the federated identity pattern?
**A:** Delegate authentication to an external identity provider such as Microsoft Entra ID or social IdPs. It removes password management from your app.

**Q3845.** What is the static content hosting pattern?
**A:** Serve static assets from storage plus CDN or Front Door instead of the compute tier. It cuts cost and improves latency.

**Q3846.** What is the geode pattern?
**A:** Deploy identical backend nodes in many regions that each serve any request, using a global data store. It gives low latency and regional failure tolerance when data replication is solved.

**Q3847.** What is the deployment stamp pattern?
**A:** Deploy multiple independent copies of the full app stack, each serving a set of tenants or a region. It scales beyond single-resource limits and isolates failure.

## 5.12 Microservices, Dapr, and Well-Architected trade-offs

**Q3848.** What is the key principle for data in microservices?
**A:** Each service owns its data store and exposes it only through APIs or events. Sharing a database couples services and prevents independent deployment.

**Q3849.** What is Dapr?
**A:** A portable runtime of building blocks for microservices, such as service invocation, state, pub/sub, bindings, secrets, and workflows, accessed through a sidecar via HTTP or gRPC. It lets you swap underlying services, for example Service Bus for Kafka, via configuration.

**Q3850.** Where can you run Dapr on Azure with managed support?
**A:** Container Apps (built-in) and AKS (Dapr extension). Both hide sidecar installation and upgrades compared to self-managing Dapr.

**Q3851.** Why would an architect pick Dapr?
**A:** To avoid hard-coding SDKs for each infrastructure service and to get consistent resiliency, mTLS, and observability across polyglot services. It is unnecessary if the app is a single service using one backing store.

**Q3852.** What is a service mesh and when is it justified?
**A:** An infrastructure layer providing mTLS, traffic splitting, and observability between services, such as the Istio-based add-on for AKS. It is justified for many services with strict security or traffic-control needs, not for a handful of apps.

**Q3853.** How should service-to-service calls be made resilient in microservices?
**A:** Use timeouts, retries with backoff, circuit breakers, and bulkheads, ideally through a library, Dapr resiliency policies, or a mesh. Synchronous chains without these produce cascading failures.

**Q3854.** Why prefer asynchronous communication between microservices where possible?
**A:** It decouples availability and scale, so a slow or down consumer does not block the caller. Synchronous calls fit queries requiring an immediate answer.

**Q3855.** What is distributed tracing used for?
**A:** Following a request across services with correlation IDs using Application Insights and OpenTelemetry. Per-service logs alone cannot show end-to-end latency.

**Q3856.** What are the five pillars of the Azure Well-Architected Framework?
**A:** Reliability, Security, Cost Optimization, Operational Excellence, and Performance Efficiency. Each design decision should consider trade-offs among them.

**Q3857.** What is a typical trade-off between reliability and cost?
**A:** Multi-region active-active gives the highest availability but roughly doubles cost and complexity. Pick the redundancy level from the stated RTO, RPO, and SLA rather than maximum by default.

**Q3858.** What is a typical trade-off between security and performance?
**A:** Deep inspection, encryption, and private connectivity add latency and cost. Accept them where data sensitivity requires, and tune with hardware offload or caching.

**Q3859.** How do you calculate composite SLA for services in series?
**A:** Multiply the SLAs, so two 99.9 percent services in series give about 99.8 percent. Adding a dependency in the critical path lowers overall availability, while redundant parallel paths raise it.

**Q3860.** What does a "design for failure" mindset imply?
**A:** Assume components will fail, and use redundancy, health probes, graceful degradation, and tested recovery. Relying on a never-failing component is a design flaw.

**Q3861.** What is graceful degradation?
**A:** The system keeps core functions running when a dependency fails, for example showing cached recommendations. It maintains user value rather than returning errors.

**Q3862.** What is the difference between RTO and RPO?
**A:** RTO is the maximum acceptable time to restore service; RPO is the maximum acceptable data loss measured in time. Both drive replication and failover design choices.

**Q3863.** Which service should you use to review a workload against the Well-Architected pillars?
**A:** The Azure Well-Architected Review assessment, together with Azure Advisor recommendations. They give prioritized, workload-specific findings.

**Q3864.** What is a recommended approach to cost-optimize a stable production tier on VMs?
**A:** Right-size using metrics, then buy reservations or a savings plan and apply Hybrid Benefit. Committing before right-sizing locks in waste.

**Q3865.** When would you choose PaaS over IaaS for a new web workload?
**A:** When you want the platform to handle patching, scaling, and availability, reducing operations effort. Pick IaaS only when you need OS-level control, unsupported software, or custom agents.

**Q3866.** Which compute choice for a legacy app that needs a specific OS configuration and cannot be containerized?
**A:** IaaS virtual machines, ideally in a scale set or availability zones for resilience. App Service and Container Apps will not host arbitrary OS-level dependencies.

**Q3867.** A new event-driven microservice processes queue messages with unpredictable bursts and long idle periods. Which hosting is most cost-efficient?
**A:** Container Apps with a KEDA queue scale rule (or Functions Flex Consumption), scaling to zero when idle. Always-on VMs or an App Service plan bill during idle time.

**Q3868.** How should operational excellence be reflected in compute design?
**A:** Use IaC, automated pipelines, safe deployment practices, monitoring with defined SLOs, and runbooks. Manual configuration in the portal does not scale or repeat.
