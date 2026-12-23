# AZ-305 Part 201 — Logging, Monitoring and Governance Design

**Covers:** Azure Monitor, Log Analytics workspace design, Application Insights, diagnostic settings, Azure Monitor Agent and DCRs, alerts, VM and Container insights, Network Watcher, Sentinel vs Defender for Cloud, Workbooks, Grafana and Prometheus, management groups and landing zones, tagging, Azure Policy, locks, Deployment Stacks, Defender for Cloud compliance, Purview, Cost Management, Advisor, Service Health, and identity governance.

---

## 1.1 Azure Monitor Fundamentals

**Q3001.** What are the two fundamental data types in Azure Monitor, and how do they differ?
**A:** Metrics are lightweight numeric time-series values (near real time, stored in a time-series database), while logs are richer records with varying structure queried with KQL in a Log Analytics workspace. Use metrics for fast alerting and charts, and logs for deep analysis and correlation.

**Q3002.** How long does Azure Monitor retain platform metrics by default?
**A:** 93 days. If you need longer history, route metrics through a diagnostic setting to a Log Analytics workspace, storage account or Event Hubs.

**Q3003.** How long is the Azure Activity log retained by default, and how do you keep it longer?
**A:** 90 days. Create a subscription-level diagnostic setting to send it to a Log Analytics workspace or storage account for longer retention or analysis.

**Q3004.** Which Azure Monitor query language is used to analyze logs?
**A:** Kusto Query Language (KQL). It is used in Log Analytics, log search alerts, Workbooks and Sentinel, so it is the common skill across the monitoring stack.

**Q3005.** What is the difference between Azure Monitor and Azure Resource Graph for finding resource information?
**A:** Azure Resource Graph queries resource inventory and configuration at scale across subscriptions (what exists and how it is configured). Azure Monitor collects telemetry about behavior and health over time (what happened).

**Q3006.** A team wants a single place to see which resources in the Activity log were deleted last week and by whom. Where do they look?
**A:** The Azure Activity log, which records control-plane operations with caller identity. It does not contain data-plane activity such as blob reads, which needs resource diagnostic logs.

**Q3007.** What is the difference between the Activity log and resource logs?
**A:** The Activity log is subscription-level control-plane events (create, delete, role changes) and is collected automatically. Resource logs are data-plane events from inside a resource and are collected only after you create a diagnostic setting.

**Q3008.** A company has resources in Azure, on-premises datacenters and AWS and wants one monitoring approach. What do you recommend?
**A:** Onboard on-premises and AWS servers with Azure Arc so they can run Azure Monitor Agent and send data to Log Analytics using DCRs. This gives consistent collection and policy-driven onboarding instead of separate tools per environment.

---

## 1.2 Log Analytics Workspace Design

**Q3009.** What is the recommended starting point for Log Analytics workspace design?
**A:** A single workspace per environment boundary (often one central workspace) unless a specific requirement forces more. Fewer workspaces simplify queries, correlation and administration, while extra workspaces are justified by sovereignty, ownership or retention needs.

**Q3010.** Name valid reasons to deploy multiple Log Analytics workspaces.
**A:** Data sovereignty or residency in different regions, separate tenants or ownership with hard access separation, avoiding cross-region egress charges, and distinct retention or cost-allocation requirements. Wanting separate team views alone is not a reason because RBAC can handle that.

**Q3011.** A company has data residency rules requiring EU data to stay in the EU and US data in the US. What workspace design fits?
**A:** One workspace in an EU region and one in a US region, with resources sending logs to the workspace in their own geography. A single global workspace would store all data in one region and violate the rule.

**Q3012.** What are the two Log Analytics access modes?
**A:** Workspace-context (the user sees all data in the workspace they have access to) and resource-context (the user sees only data for resources they have Azure RBAC access to). Resource-context lets app teams query only their own logs in a shared workspace.

**Q3013.** App teams must query only the logs of their own VMs, but you want one central workspace. What do you configure?
**A:** Use resource-context access mode and give each team Azure RBAC (such as Reader or Monitoring Reader) on their resources, with the workspace access control mode set to use resource or workspace permissions. This avoids creating a workspace per team.

**Q3014.** How can you restrict a user to specific tables in a workspace, such as SecurityEvent but not other tables?
**A:** Use table-level Azure RBAC with a custom role that grants read action on the specific table. This is finer than workspace-level roles like Log Analytics Reader that expose all tables.

**Q3015.** Which built-in role lets a user read and query all data in a workspace but not change its configuration?
**A:** Log Analytics Reader. Log Analytics Contributor additionally allows managing settings, solutions and data sources.

**Q3016.** How can an analyst query data across several workspaces in one KQL query?
**A:** Use the workspace() function (cross-workspace query) or select multiple workspaces in the query scope. It works but is slower than a single workspace, which is another reason to consolidate where allowed.

**Q3017.** A security team wants SIEM data separated from operational logs with different access and retention. What workspace design is common?
**A:** A dedicated workspace for Microsoft Sentinel and a separate one for operational monitoring when ownership, access or retention differ. If the same team owns both and requirements match, a single workspace is cheaper to run.

**Q3018.** What does a dedicated cluster for Log Analytics provide?
**A:** Customer-managed keys, availability zone support in supported regions, and pooling of a large commitment tier across multiple workspaces linked to the cluster. It is for high-volume or compliance-driven scenarios, not small estates.

**Q3019.** How do you let virtual machines in a private network send telemetry to Azure Monitor without public internet?
**A:** Use an Azure Monitor Private Link Scope (AMPLS) with private endpoints. Public ingestion and query access can then be disabled on the workspace.

**Q3020.** A managed service provider must view logs in many customer tenants. What is the least administrative approach?
**A:** Use Azure Lighthouse to delegate access to the customer subscriptions and workspaces, then query them from the provider tenant. It avoids guest accounts in every tenant.

---

## 1.3 Table Plans, Retention and Commitment Tiers

**Q3021.** What are the three Log Analytics table plans?
**A:** Analytics (full KQL, alerts, default), Basic (cheaper ingestion for high-volume troubleshooting logs with limited queries) and Auxiliary (very low cost for rarely queried data with long retention). Choosing by query need and ingestion volume controls cost.

**Q3022.** When is the Basic table plan appropriate?
**A:** For high-volume verbose logs such as container or debug logs that you query occasionally for troubleshooting. Basic has cheaper ingestion but limited KQL, short interactive retention, per-query charges and no log search alerts, so it is wrong for alert-driving data.

**Q3023.** When is the Auxiliary table plan appropriate?
**A:** For high-volume, low-value data kept for compliance or occasional forensics, such as firewall or network flow logs. It is the cheapest ingestion with long-term retention but has limited query capability and slower queries.

**Q3024.** Which plan must a table use if a log search alert rule is built on it?
**A:** Analytics. Basic and Auxiliary tables do not support log search alerts, so alert-driving data must stay on Analytics.

**Q3025.** What is the difference between interactive retention and total retention?
**A:** Interactive retention is how long data is fully queryable in the workspace. Total retention adds long-term retention after that, where data is cheaper and is accessed with search jobs or restore, and total retention can reach 12 years.

**Q3026.** What is the default interactive retention in a Log Analytics workspace, and how does it differ for Application Insights data?
**A:** Default is 30 days for Analytics tables, extendable up to 2 years. Workspace-based Application Insights tables default to 90 days with no extra retention charge for that period.

**Q3027.** A regulation requires keeping security logs for 7 years but only the last 90 days are queried. How do you minimize cost?
**A:** Set interactive retention to 90 days and total retention to 7 years on the table. Long-term retention is billed at a much lower rate than keeping everything interactive.

**Q3028.** How do you query data that is in long-term retention but outside interactive retention?
**A:** Run a search job to pull matching records into a new results table, or restore a time range of data into a temporary table. Normal queries do not reach it directly.

**Q3029.** What are commitment tiers on a Log Analytics workspace?
**A:** A fixed daily ingestion commitment (starting at 100 GB per day) billed at a discounted effective per-GB rate compared with pay-as-you-go, with a 31-day commitment period. They save money when daily ingestion is consistently high.

**Q3030.** A workspace ingests about 300 GB per day steadily and cost must be minimized. What pricing do you choose?
**A:** A commitment tier sized near the steady volume. Pay-as-you-go costs more per GB at that volume, while an oversized tier wastes money.

**Q3031.** What ingestion-time features reduce Log Analytics cost without losing needed data?
**A:** Workspace transformation DCRs or DCR transformations to filter rows and drop columns before storage, moving noisy tables to Basic or Auxiliary, and filtering at the agent with XPath or facility filters. A daily cap is a blunt tool that stops collection and can lose security data.

---

## 1.4 Application Insights

**Q3032.** What is the current Application Insights architecture regarding storage?
**A:** Workspace-based only, because classic Application Insights resources were retired. Telemetry is stored in a Log Analytics workspace, enabling shared RBAC, customer-managed keys, commitment tiers and cross-resource queries.

**Q3033.** Which ingestion identifier should you use for new Application Insights instrumentation?
**A:** The connection string, not the bare instrumentation key. Connection strings support regional endpoints and the newer features, and instrumentation-key-only ingestion is being phased out.

**Q3034.** How can you ensure only authenticated apps send telemetry to Application Insights?
**A:** Enable Microsoft Entra authentication for ingestion with managed identities and disable local (key-based) authentication. This blocks anyone who merely copies the key.

**Q3035.** What is the recommended direction for instrumenting new applications for Application Insights?
**A:** The OpenTelemetry-based Azure Monitor distro, which is vendor-neutral and the strategic path versus the older proprietary SDKs. Auto-instrumentation is also available for supported hosts like App Service.

**Q3036.** A team wants telemetry from an App Service web app without changing code. What do you recommend?
**A:** Enable Application Insights auto-instrumentation (codeless attach) on the App Service. It is the least administrative effort, while SDK instrumentation is needed only for custom telemetry.

**Q3037.** How do you reduce Application Insights ingestion cost while keeping statistically valid telemetry?
**A:** Use sampling, which keeps a percentage of telemetry while preserving correlated items. A daily cap only stops ingestion once reached and can lose critical data.

**Q3038.** A company needs to know whether its public website is reachable from multiple global locations every few minutes and be alerted when it is not. What feature fits?
**A:** Application Insights availability tests (standard tests, or custom TrackAvailability tests) running from multiple locations, with an alert rule. The legacy URL ping test is being retired in favor of standard tests.

**Q3039.** Which Application Insights features help map dependencies and find the slow component in a distributed microservices app?
**A:** Application Map and end-to-end transaction (distributed tracing) views. They use operation correlation to show calls between services and where latency or failures occur.

---

## 1.5 Diagnostic Settings and Log Routing

**Q3040.** What is a diagnostic setting?
**A:** A per-resource (or per-subscription for the Activity log) configuration that selects log categories and metrics and routes them to destinations. Without one, resource logs are not collected.

**Q3041.** What destinations can a diagnostic setting send to?
**A:** Log Analytics workspace, Azure Storage account, Azure Event Hubs, and Azure Monitor partner solutions. A single setting can combine several destinations.

**Q3042.** Which destination do you pick to stream logs to a third-party SIEM such as Splunk?
**A:** Event Hubs, which is the standard integration point for external tools. Storage is for archiving and Log Analytics is for Azure-native analysis.

**Q3043.** Which destination is cheapest for long-term retention of logs that are rarely read?
**A:** Azure Storage, ideally with lifecycle management to move blobs to cool or archive tiers. Log Analytics is for querying, not cheap archival, unless you use long-term retention or Auxiliary plan.

**Q3044.** What regional constraint applies when sending diagnostic logs to a storage account?
**A:** The storage account must be in the same region as the resource being monitored. Log Analytics workspaces and Event Hubs can be in a different region from the resource.

**Q3045.** How many diagnostic settings can a single resource have?
**A:** Up to five, and each can target different destinations. Plan categories so you do not duplicate costly ingestion.

**Q3046.** Which table mode should diagnostic settings use when sending to Log Analytics, and why?
**A:** Resource-specific (dedicated) tables where supported, rather than the legacy AzureDiagnostics table. Resource-specific tables have better query performance, schema, RBAC granularity and support for table plans and retention per table.

**Q3047.** An auditor requires diagnostic logging enabled on every new storage account and key vault across 40 subscriptions. What do you recommend?
**A:** Assign Azure Policy initiatives with DeployIfNotExists effect that create diagnostic settings pointing to the central workspace, with remediation tasks for existing resources. Manual configuration does not scale and drifts.

**Q3048.** How do you send Microsoft Entra sign-in and audit logs to Log Analytics or a SIEM?
**A:** Create a diagnostic setting at the Microsoft Entra ID level (requires appropriate Entra licensing for sign-in logs) and route to Log Analytics, Storage or Event Hubs. Entra portal retains sign-in data only for a short period by default.

**Q3049.** What is workspace data export, and how does it differ from a diagnostic setting?
**A:** Data export continuously sends selected tables already in a Log Analytics workspace to Storage or Event Hubs. A diagnostic setting routes from the source resource, so export is used when data must be both queried in Log Analytics and copied out.

**Q3050.** What is the Logs Ingestion API used for?
**A:** Sending custom data from applications or scripts into Log Analytics tables using a DCR and DCE, with Entra authentication. It replaces the older HTTP Data Collector API.

**Q3051.** Which Azure Monitor feature lets you pre-process or filter incoming data from any source before it is stored?
**A:** Data collection rule transformations written in KQL (including workspace transformation DCRs for sources without their own DCR). They cut cost and can remove sensitive fields.

---

## 1.6 Azure Monitor Agent and Data Collection Rules

**Q3052.** Which agent replaces the Log Analytics agent (MMA/OMS) for collecting guest OS data?
**A:** Azure Monitor Agent (AMA). The Log Analytics agent was retired in August 2024, so any design still using it must migrate.

**Q3053.** What is a data collection rule (DCR)?
**A:** A declarative definition of what data to collect, how to transform it and where to send it. AMA gets its configuration from DCRs associated to machines, so changes apply without touching the agent.

**Q3054.** What advantages does AMA have over the legacy agent?
**A:** Granular per-machine collection through multiple DCRs, ingestion filtering and transformations, managed identity authentication, and no shared workspace key. It also removes the single-workspace limitation of the old agent by allowing multiple destinations.

**Q3055.** How does AMA authenticate to Azure Monitor?
**A:** With a managed identity (system-assigned on Azure VMs, or the Arc identity for hybrid machines), not a workspace key. This removes secrets to rotate.

**Q3056.** How does an on-premises Windows server send performance counters to Log Analytics using AMA?
**A:** Make it Azure Arc-enabled, install AMA through the Arc extension, and associate a DCR for the counters. Arc provides the Azure resource identity that AMA needs.

**Q3057.** What is a data collection endpoint (DCE) and when is it required?
**A:** A regional ingestion and configuration endpoint, required for Logs Ingestion API scenarios and for private link configuration of AMA. Standard AMA collection to a public workspace does not need one.

**Q3058.** How do you ensure every new VM automatically gets AMA and the correct DCR?
**A:** Assign Azure Policy initiatives that deploy the AMA extension, a managed identity and the DCR association with DeployIfNotExists. This enforces monitoring as part of the landing zone.

**Q3059.** Which data can AMA collect for a Windows VM that you filter at source to reduce cost?
**A:** Specific Windows event log entries using XPath queries (for example only certain event IDs or levels), plus selected performance counters. Collecting the whole Security log is expensive and rarely necessary.

**Q3060.** How do you collect Linux Syslog with AMA while limiting volume?
**A:** Define the Syslog data source in a DCR selecting specific facilities and minimum log levels. Collecting all facilities at debug level inflates ingestion.

**Q3061.** Can one VM send different data to different workspaces with AMA?
**A:** Yes, by associating multiple DCRs, each with its own destination. This supports separating security logs from operational logs, which the legacy agent could do only with multi-homing limits.

**Q3062.** What is a workspace transformation DCR?
**A:** A DCR with a KQL transformation applied by the workspace to incoming data for supported tables, even from sources without their own DCR. It is useful for filtering or masking data from diagnostic settings.

**Q3063.** What is the Azure Monitor equivalent of installing agents for monitoring PaaS services such as Azure SQL Database?
**A:** None is needed. PaaS services emit platform metrics and resource logs, which you route with diagnostic settings, and you cannot install AMA on them.

---

## 1.7 Alerts and Action Groups

**Q3064.** What are the main Azure Monitor alert rule types?
**A:** Metric alerts, log search alerts, Activity log alerts, Service Health alerts, Prometheus alerts and Application Insights smart detection. Pick by data source and latency needed.

**Q3065.** When should you use a metric alert instead of a log search alert?
**A:** When you need near-real-time detection on numeric platform metrics at lower cost. Log search alerts run KQL on a schedule and fit complex conditions across logs, with higher latency and cost.

**Q3066.** What is a dynamic threshold on a metric alert?
**A:** A machine-learning-based threshold that learns historical patterns and seasonality and alerts on deviations. It avoids hand-tuning static values for metrics with varying baselines.

**Q3067.** A company wants one alert rule to monitor CPU on all VMs in a subscription. What is the least administrative approach?
**A:** Create a metric alert rule scoped to the subscription or resource group for that resource type and region, so it applies to all current and future VMs. Creating one rule per VM does not scale.

**Q3068.** What is an action group?
**A:** A reusable collection of notifications and actions triggered by alerts, shared across many alert rules. Notifications include email, SMS, voice and push, and actions include Logic Apps, Azure Functions, Automation runbooks, webhooks, ITSM and Event Hubs.

**Q3069.** An alert should open a ServiceNow incident automatically. What do you configure?
**A:** An action group with an ITSM connector (or a secure webhook or Logic App to the ServiceNow API). A notification email alone would require manual ticket creation.

**Q3070.** How do you suppress alert notifications during a planned maintenance window?
**A:** Use alert processing rules scoped to the affected resources with a schedule to suppress actions. Disabling and re-enabling each alert rule is error-prone.

**Q3071.** How can an alert trigger automatic remediation, such as restarting a service?
**A:** Attach an action group that runs an Automation runbook, Azure Function or Logic App. Use managed identity for the automation with least privilege.

**Q3072.** What does the common alert schema provide?
**A:** A single standardized JSON payload across alert types for webhooks, Logic Apps and Functions. Integrations then do not need per-alert-type parsing.

**Q3073.** What is the difference between stateful and stateless alerts?
**A:** Stateful alerts (metric alerts and optionally log alerts) fire once and auto-resolve when the condition clears, avoiding repeated notifications. Stateless alerts notify each time the condition is evaluated true.

**Q3074.** How do you get notified when a specific Azure resource is deleted or a role assignment is created?
**A:** Create an Activity log alert on the relevant operation (for example Microsoft.Authorization/roleAssignments/write) with an action group. Metric alerts do not see control-plane events.

---

## 1.8 VM Insights, Container Insights and Network Watcher

**Q3075.** What does VM insights provide?
**A:** Prebuilt performance views and optional dependency mapping for Azure VMs, scale sets and Arc-enabled servers, using AMA and a DCR sending data to Log Analytics. It gives fast out-of-the-box monitoring without building dashboards.

**Q3076.** Which agent does VM insights use to collect guest performance data today?
**A:** Azure Monitor Agent, replacing the Log Analytics agent. The Dependency agent is optional and only needed for the process and connection map feature.

**Q3077.** What does Container insights monitor?
**A:** Performance and health of AKS and Arc-enabled Kubernetes clusters, including node, pod and container metrics and container logs. It uses a containerized AMA deployed as a DaemonSet and sends data to Log Analytics.

**Q3078.** Which Container insights log table suits the Basic table plan?
**A:** ContainerLogV2, which supports the Basic plan. Moving verbose stdout and stderr to Basic cuts cost for logs used mainly for occasional troubleshooting.

**Q3079.** What is the recommended solution for Kubernetes metrics that use PromQL?
**A:** Azure Monitor managed service for Prometheus with an Azure Monitor workspace, visualized in Azure Managed Grafana. It removes the burden of running and scaling your own Prometheus.

**Q3080.** What is Network Watcher and when is it enabled?
**A:** A regional network diagnostic and monitoring service, automatically enabled for a region when you create or update a virtual network there. It offers topology, connection troubleshooting, IP flow verify, next hop and packet capture.

**Q3081.** A VM cannot reach another VM and you suspect an NSG rule. Which Network Watcher tool pinpoints which rule blocks the traffic?
**A:** IP flow verify, which checks a 5-tuple against effective NSG rules and names the rule allowing or denying. Next hop checks routing, not NSG rules.

**Q3082.** Traffic from a VM to an on-premises network is going the wrong way. Which tool shows the routing decision?
**A:** Next hop, which reports the next hop type and IP for a destination and so reveals a bad UDR or route. Packet capture is for payload-level analysis.

**Q3083.** Which Network Watcher feature gives continuous end-to-end connectivity and latency monitoring between endpoints, including to on-premises?
**A:** Connection monitor, which tests reachability and latency over time and alerts on failures. Connection troubleshoot is a one-time check.

**Q3084.** Which flow logging should a new design use for network traffic analysis, and why?
**A:** Virtual network flow logs with Traffic Analytics. NSG flow logs are being retired, so new designs should not depend on them.

**Q3085.** Where do Network Watcher flow logs get stored and how can you analyze them visually?
**A:** Flow logs are written to a storage account, and enabling Traffic Analytics processes them into a Log Analytics workspace for visual analysis of traffic patterns, top talkers and blocked flows.

---

## 1.9 Sentinel, Defender for Cloud, Workbooks and Grafana

**Q3086.** What is the main difference between Microsoft Sentinel and Microsoft Defender for Cloud?
**A:** Sentinel is a cloud-native SIEM and SOAR that collects and correlates security data from everywhere for threat hunting and incident response. Defender for Cloud is a CNAPP that assesses posture (CSPM) and protects workloads (CWP) with recommendations and alerts.

**Q3087.** A company needs to correlate security events from Azure, Microsoft 365, firewalls and AWS and automate incident response. What service?
**A:** Microsoft Sentinel, using data connectors, analytics rules and playbooks built on Logic Apps. Defender for Cloud alone does not ingest and correlate arbitrary third-party logs.

**Q3088.** What storage and query foundation does Microsoft Sentinel use?
**A:** A Log Analytics workspace, so workspace design, RBAC, retention and table plan decisions affect Sentinel cost and capability. Sentinel is now managed alongside Defender XDR in the Defender portal.

**Q3089.** How do Defender for Cloud alerts get into Sentinel?
**A:** Through the Defender for Cloud data connector, which streams alerts and incidents into the Sentinel workspace. Continuous export in Defender for Cloud can also send data to Log Analytics or Event Hubs.

**Q3090.** What is an Azure Workbook?
**A:** An interactive, parameterized report combining text, metrics, KQL logs and Resource Graph queries across resources and subscriptions. Use it for shareable operational views, while simple tile dashboards cannot offer that interactivity.

**Q3091.** A team needs a dashboard showing logs, metrics and inventory across multiple subscriptions with dropdown filters. Which feature fits?
**A:** Azure Workbooks, which support cross-resource queries and parameters. Basic Azure dashboards have limited filtering and query capabilities.

**Q3092.** What is Azure Managed Grafana?
**A:** A managed Grafana service integrated with Entra ID and Azure data sources including Azure Monitor and managed Prometheus. It is the choice when teams already use Grafana dashboards or need Prometheus-based visualization.

**Q3093.** A platform team runs AKS and wants Prometheus metrics without managing Prometheus servers or storage. What do you recommend?
**A:** Enable Azure Monitor managed service for Prometheus for the cluster and use Azure Managed Grafana for dashboards. This offloads scaling, HA and retention of self-managed Prometheus.

**Q3094.** How do you share log analysis results with business users in Power BI?
**A:** Export a Log Analytics query to Power BI or use the Azure Data Explorer/Log Analytics connector. Business users then use familiar tools without needing KQL access to the workspace.

---

## 1.10 Management Groups, Landing Zones and Tagging

**Q3095.** What is the purpose of management groups?
**A:** To organize subscriptions into a hierarchy and apply Azure RBAC and Azure Policy once at a scope that is inherited by all child subscriptions. They are above subscriptions and below the tenant root group.

**Q3096.** What are the depth limits of a management group hierarchy?
**A:** Up to six levels of depth, not counting the tenant root group or the subscription level. Keep hierarchies shallow and based on policy and RBAC needs, not mirroring the org chart.

**Q3097.** What is the recommended management group structure in the Cloud Adoption Framework Azure landing zone?
**A:** Intermediate root, then Platform (identity, management, connectivity), Landing zones (corp and online), Sandbox and Decommissioned. This separates platform services from workloads and applies policy at the right level.

**Q3098.** What is the difference between a platform landing zone and an application landing zone?
**A:** Platform landing zones host shared services such as networking, identity and management owned by a central team. Application landing zones are subscriptions for workload teams that inherit guardrails from the management group hierarchy.

**Q3099.** Why use separate subscriptions rather than just resource groups for isolation?
**A:** Subscriptions are a boundary for quotas and limits, billing, RBAC and policy blast radius. Resource groups are only a lifecycle grouping and do not give quota or billing isolation.

**Q3100.** What is subscription vending?
**A:** An automated process to provision new, pre-configured subscriptions placed in the right management group with networking, policy and RBAC. It gives workload teams self-service speed while keeping governance consistent.

**Q3101.** Where should corporate-connected workloads and internet-facing workloads be separated in a CAF landing zone design?
**A:** Under separate management groups, Corp for private connectivity workloads and Online for internet-facing ones. Different policies, such as denying public IPs in Corp, then apply cleanly.

**Q3102.** What is the purpose of a Sandbox management group?
**A:** A place for experimentation with relaxed policy and no connectivity to corporate networks. It keeps experiments from affecting production and still enforces cost and security basics.

**Q3103.** A Global Administrator cannot see any Azure subscriptions in the tenant. How do they manage all of them?
**A:** Enable Elevate access for Global Administrators, which grants User Access Administrator at the root scope. They should then assign roles appropriately and remove the elevation.

**Q3104.** Are tags inherited from a resource group to its resources?
**A:** No, tags are not inherited by default. Use Azure Policy (Modify, such as the built-in Inherit a tag from the resource group) or the Cost Management tag inheritance setting for reporting.

**Q3105.** How do you enforce that every resource group has a CostCenter tag?
**A:** Assign a policy with Deny to block creation without the tag, or Modify to add or fix the tag automatically. Audit alone only reports non-compliance.

**Q3106.** What are the limits and behaviors of tags that matter for strategy?
**A:** Up to 50 tag name-value pairs per resource, tag names are case-insensitive while values are case-sensitive, and not every resource type supports tags. Tags are metadata for cost, ownership and automation, not a security boundary.

---

## 1.11 Azure Policy

**Q3107.** What does Azure Policy do, and how does it differ from Azure RBAC?
**A:** Azure Policy evaluates resource properties against rules to enforce standards and assess compliance, regardless of who acts. RBAC controls which actions a user or identity is allowed to perform.

**Q3108.** Which policy effect blocks creation of non-compliant resources?
**A:** Deny. Audit only flags non-compliance and creates a warning event without stopping the deployment.

**Q3109.** What is the difference between Audit and AuditIfNotExists?
**A:** Audit flags a resource that itself violates the rule. AuditIfNotExists flags a resource when a related resource is missing, such as a VM without a particular extension.

**Q3110.** What is the difference between Append and Modify?
**A:** Append adds fields at create or update time and cannot change existing resources. Modify can add, update or remove properties and tags, supports remediation of existing resources, and uses a managed identity, so it is preferred for tags.

**Q3111.** What does DeployIfNotExists do, and what does it require?
**A:** It deploys a related resource (such as a diagnostic setting or extension) when the condition is met and the resource is missing. It needs a managed identity with the roles to deploy, and runs after the main resource is created.

**Q3112.** Existing resources are non-compliant with a DeployIfNotExists policy. How do you fix them?
**A:** Create a remediation task, because DINE and Modify act automatically only on new or updated resources. Remediation uses the policy assignment managed identity to deploy the missing configuration.

**Q3113.** What is an initiative (policy set)?
**A:** A group of policy definitions assigned as one unit with shared parameters and a combined compliance view. Use initiatives for standards such as the Microsoft cloud security benchmark rather than assigning dozens of policies one by one.

**Q3114.** A workload team needs a justified exception from a policy on one resource group. What is the right mechanism?
**A:** Create a policy exemption (Waiver or Mitigated category) with an optional expiry on that scope. Excluding it via assignment exclusion is less auditable and removes it from evaluation silently.

**Q3115.** You want to test a new Deny policy without blocking deployments. What do you do?
**A:** Assign it with enforcement mode DoNotEnforce, or use Audit first, and review compliance results. Then switch to Default enforcement once the impact is understood.

**Q3116.** How often does Azure Policy evaluate compliance for existing resources?
**A:** A standard compliance scan runs about every 24 hours, plus evaluation on resource create or update and on new assignments. You can trigger an on-demand scan.

**Q3117.** What is the policy definition mode and why does it matter?
**A:** Indexed evaluates only resource types that support tags and location, while All evaluates all resource types, including resource groups and subscriptions. Use All for policies targeting those scopes or types that do not support tags.

**Q3118.** How do you enforce that resources can only be deployed in approved regions?
**A:** Assign the built-in Allowed locations policy with Deny at a management group. Remember that global resources and the resource group location have special handling, so test the scope.

**Q3119.** How can you audit settings inside a VM, such as a password policy or installed software, using Azure Policy?
**A:** Use Azure Machine Configuration (formerly guest configuration) policies, which audit and optionally enforce OS settings via an extension on Azure and Arc machines. Standard policies only see ARM resource properties.

**Q3120.** A policy assignment at a management group should not apply to one child subscription. What do you use?
**A:** Add the subscription as an exclusion (not scope) on the assignment, or use an exemption if you need auditability and expiry. Redesigning the hierarchy is a heavier alternative.

**Q3121.** What identity does a DeployIfNotExists or Modify assignment use and what is a common pitfall?
**A:** A system- or user-assigned managed identity that must have the roles listed in the policy definition (for example Contributor or Log Analytics Contributor). If the identity lacks permissions, remediation fails.

**Q3122.** What is the evaluation order of policy effects when a resource is created?
**A:** Disabled is checked first, then Append and Modify, then Deny, then Audit. Resource Provider processes request before DeployIfNotExists and AuditIfNotExists run afterward.

---

## 1.12 Blueprints, Locks and Deployment Stacks

**Q3123.** What is the status of Azure Blueprints and what replaces it?
**A:** Azure Blueprints is deprecated (retirement in July 2026). Use Template Specs for versioned ARM or Bicep templates, Deployment Stacks for lifecycle management, and Azure Policy for governance.

**Q3124.** What do Deployment Stacks add over a regular ARM or Bicep deployment?
**A:** They manage a set of resources as one unit with the ability to delete or detach resources removed from the template, and deny settings that block changes or deletes by others. Regular deployments are incremental and leave orphaned resources.

**Q3125.** What is a template spec?
**A:** An Azure resource that stores an ARM or Bicep template for reuse, versioned and shared with RBAC. Teams deploy it without needing access to the template source repository.

**Q3126.** What are the two resource lock levels?
**A:** CanNotDelete (users can read and modify but not delete) and ReadOnly (users can only read, effectively like Reader permissions for control-plane changes). Locks apply regardless of the user's RBAC role.

**Q3127.** Who can create or delete a resource lock?
**A:** Users with Microsoft.Authorization/locks/* permissions, which are held by Owner and User Access Administrator. A Contributor cannot remove locks.

**Q3128.** A ReadOnly lock is placed on a storage account and an application can no longer list account keys. Why?
**A:** Listing keys is a POST operation to the control plane, and ReadOnly locks block operations that are not simple reads. Use CanNotDelete if you only want to prevent deletion.

**Q3129.** Do resource locks protect against data-plane operations such as deleting a blob?
**A:** No, locks apply to control-plane management operations only. Use blob soft delete, immutability and RBAC to protect data.

**Q3130.** How do locks inherit across scopes?
**A:** A lock at a subscription or resource group applies to all child resources, including ones added later. The most restrictive lock wins.

---

## 1.13 Defender for Cloud Compliance and Microsoft Purview

**Q3131.** How do you assess Azure resources against standards such as PCI DSS or ISO 27001 and show progress to auditors?
**A:** Use the Defender for Cloud regulatory compliance dashboard, adding the standard as a compliance initiative and exporting reports. It maps Azure Policy assessments to the standard controls.

**Q3132.** Which security baseline initiative is assigned by default in Defender for Cloud?
**A:** The Microsoft cloud security benchmark. It drives the secure score and recommendations out of the box.

**Q3133.** What is the difference between foundational CSPM and Defender CSPM?
**A:** Foundational CSPM is free and provides secure score, recommendations and compliance assessments. Defender CSPM is a paid plan adding attack path analysis, cloud security explorer, agentless scanning and governance rules.

**Q3134.** How can Defender for Cloud assign owners and due dates to security recommendations?
**A:** Use governance rules that assign owners and remediation timeframes to recommendations. This drives accountability and tracks overdue items.

**Q3135.** What is Microsoft Purview used for in a governance design?
**A:** Data governance and compliance: the Data Map and Unified Catalog for discovering, classifying and cataloging data across Azure, on-premises and multicloud, plus information protection, DLP and compliance solutions. It governs data, not Azure resource configuration.

**Q3136.** A company wants to discover and classify sensitive data in Azure SQL, ADLS and S3 with lineage. What service?
**A:** Microsoft Purview, which scans sources, applies classifications and sensitivity labels and shows lineage. Defender for Cloud does not catalog and classify data for governance.

**Q3137.** Where do auditors get Microsoft's own compliance reports, such as SOC and ISO attestations for Azure?
**A:** The Service Trust Portal. It provides Microsoft's audit reports, not an assessment of your own workloads, which is what Defender for Cloud compliance provides.

---

## 1.14 Cost Management, Advisor and Health

**Q3138.** What can an Azure Cost Management budget do when a threshold is crossed?
**A:** Send notifications and trigger action groups, but it does not stop or delete resources on its own. Pair it with an action group invoking automation if enforcement is required.

**Q3139.** At which scopes can budgets be created?
**A:** Management group, subscription and resource group scopes, and billing scopes. Choose the scope that matches the owner accountable for the spend.

**Q3140.** How can you allocate shared costs and report cost by department when tags are missing or inconsistent?
**A:** Use Cost Management cost allocation rules and tag inheritance, and enforce tags with Azure Policy. Showback or chargeback depends on consistent tagging or subscription structure.

**Q3141.** How do you detect unexpected spending spikes automatically?
**A:** Create anomaly alerts in Cost Management, which use ML to detect unusual spend and email subscribers. Static budgets only catch breaching a fixed amount.

**Q3142.** What are the five pillars Azure Advisor recommends across?
**A:** Reliability, Security, Cost Optimization, Operational Excellence and Performance. Advisor is a personalized recommendation engine and does not enforce changes.

**Q3143.** Where do you find idle or underutilized VMs and reservation purchase suggestions?
**A:** Azure Advisor cost recommendations, which suggest right-sizing, shutdown of low-utilization VMs and reservations or savings plans. Cost Management shows spend but Advisor provides optimization advice.

**Q3144.** What is the difference between Azure Service Health and Resource Health?
**A:** Service Health reports Azure-wide service issues, planned maintenance and advisories affecting your subscriptions and regions. Resource Health reports the health of a specific resource, such as one VM.

**Q3145.** How do you get notified when an Azure service outage affects your regions?
**A:** Create a Service Health alert with an action group filtered on your subscriptions, services and regions. Azure status page is global and not personalized.

**Q3146.** A single VM is unavailable but no Azure incident is shown. Where do you check first for platform causes?
**A:** Resource Health, which shows whether the platform or the user caused the unavailability. Service Health covers broader service events.

**Q3147.** What is the Well-Architected Framework tooling that gives workload-level guidance beyond Advisor?
**A:** The Azure Well-Architected Review assessment, which asks structured questions per pillar and generates recommendations. Advisor analyzes deployed resource configuration automatically.

---

## 1.15 Identity Governance

**Q3148.** What is Privileged Identity Management (PIM)?
**A:** A Microsoft Entra feature providing just-in-time, time-bound and approval-based activation of privileged Entra and Azure resource roles. It reduces standing privilege and provides audit trails.

**Q3149.** What is the difference between eligible and active role assignments in PIM?
**A:** Eligible assignments must be activated (with MFA, justification or approval) for a limited time, while active assignments are usable immediately. Prefer eligible for administrators.

**Q3150.** A company wants admins to hold Owner on production subscriptions only when needed, with approval and MFA. What do you recommend?
**A:** Make them eligible for Owner through PIM for Azure resources with approval, MFA and a maximum activation duration. Permanent Owner assignments violate least privilege.

**Q3151.** What do access reviews do?
**A:** They periodically have reviewers recertify access to groups, applications, Azure roles and Entra roles, and can auto-remove access not approved. Use them to limit access creep, especially for guests.

**Q3152.** Guest users added to Teams-connected groups accumulate over time. How do you control this with minimal effort?
**A:** Configure recurring access reviews of the guest users on those groups with group owners as reviewers and auto-apply results to remove denied or unreviewed guests. Manual cleanup does not scale.

**Q3153.** What is entitlement management?
**A:** A governance feature where access packages bundle groups, apps and sites with request, approval, expiration and review policies. It enables self-service access requests, including for external users from connected organizations.

**Q3154.** A partner company's employees need time-limited access to several apps and an Entra group with manager approval. What do you use?
**A:** An entitlement management access package for the connected organization with approval and an expiration. Inviting guests manually gives no lifecycle control.

**Q3155.** What are lifecycle workflows?
**A:** Entra ID Governance automation for joiner, mover and leaver tasks, such as sending welcome emails, adding users to groups and removing access at departure based on attributes like hire date. It reduces manual onboarding and offboarding errors.

**Q3156.** Which license family covers PIM, access reviews, entitlement management and lifecycle workflows?
**A:** Microsoft Entra ID P2 covers PIM and access reviews and entitlement management, while Microsoft Entra ID Governance adds the advanced capabilities including lifecycle workflows. Check licensing for the specific feature.

**Q3157.** How should emergency access (break-glass) accounts be handled in a governance design?
**A:** Keep at least two cloud-only accounts with strong credentials excluded from Conditional Access and monitored with alerts on sign-in. They should be permanent Global Administrators because PIM or MFA failure is the scenario they cover.

**Q3158.** What is the best way to give a vendor read access to a resource group for 30 days automatically?
**A:** Use an access package or a time-bound PIM eligible assignment with an end date. A permanent role assignment depends on someone remembering to remove it.
