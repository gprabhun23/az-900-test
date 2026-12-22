# Part 02 — Benefits of Cloud Services and Cloud Service Types (Skill Group 1, continued)

**Covers:** high availability · scalability · reliability · predictability · security · governance · manageability · IaaS · PaaS · SaaS

---

## 2.1 High Availability and Scalability

**Q102.** What is high availability?
**A:** Keeping a service up and running with minimal downtime, usually backed by an SLA.

**Q103.** What is an SLA?
**A:** A Service Level Agreement: the provider's formal commitment on uptime and connectivity, with compensation (service credits) if missed.

**Q104.** What does a 99.9% SLA allow in downtime per year?
**A:** About 8.76 hours.

**Q105.** What does a 99.99% SLA allow in downtime per year?
**A:** About 52.6 minutes.

**Q106.** Does a higher SLA percentage mean less downtime?
**A:** Yes. More nines means less allowed downtime.

**Q107.** How can you raise the availability of an app in Azure?
**A:** Use redundancy: multiple instances, availability zones, and multiple regions.

**Q108.** What is scalability?
**A:** The ability to increase or decrease resources to handle changing workload demand.

**Q109.** What is vertical scaling?
**A:** Adding more power (CPU, RAM) to an existing instance (scale up), or reducing it (scale down).

**Q110.** What is horizontal scaling?
**A:** Adding or removing instances (scale out or scale in).

**Q111.** Scale up or scale out: adding more VMs behind a load balancer?
**A:** Scale out.

**Q112.** Scale up or scale out: moving a VM to a larger size?
**A:** Scale up.

**Q113.** What is elasticity?
**A:** The ability to scale automatically (up and down) in response to real-time demand.

**Q114.** What is the difference between scalability and elasticity?
**A:** Scalability is the capability to grow or shrink; elasticity is doing so automatically as demand changes.

**Q115.** What Azure feature automatically adds or removes instances based on load?
**A:** Autoscale (for example with VM Scale Sets or App Service).

**Q116.** Why is cloud scalability valuable for seasonal businesses?
**A:** They can scale out for peak season and scale in afterward, paying only for what they need.

**Q117.** What is the cost benefit of elasticity?
**A:** You avoid paying for idle capacity during low demand.

**Q118.** What does it mean to be "highly available" across regions?
**A:** The app continues working even if an entire region fails, because a copy runs in another region.

**Q119.** Which Azure feature protects against a single datacenter failure within a region?
**A:** Availability zones.

**Q120.** What protects against a full region outage?
**A:** Multi-region deployment, with region pairs and services like Traffic Manager or Front Door.

**Q121.** What is a composite SLA?
**A:** The combined SLA of multiple services used together. It is calculated by multiplying individual SLAs, and is usually lower.

**Q122.** Two services each have a 99.9% SLA and your app depends on both. Is the composite higher or lower than 99.9%?
**A:** Lower (about 99.8%).

**Q123.** If an app can use redundant paths, does the composite SLA go up?
**A:** Yes. Redundancy can raise it above the single-service SLA.

**Q124.** What do service credits mean when Microsoft misses an SLA?
**A:** A partial refund or credit on your bill for the affected service.

**Q125.** Does a free-tier service generally have an SLA?
**A:** Usually no. Free and preview services typically have no SLA.

**Q126.** Do services in preview have SLAs?
**A:** No, previews are generally excluded from SLAs.

**Q127.** Does using more Azure services always increase availability?
**A:** No. Each added dependency can lower the composite SLA unless built redundantly.

---

## 2.2 Reliability and Predictability

**Q128.** What is reliability in the cloud?
**A:** The ability of a system to recover from failures and keep working.

**Q129.** How does the cloud help reliability?
**A:** Decentralized, global infrastructure with redundancy, availability zones, and region pairs.

**Q130.** What is resiliency?
**A:** The ability of a system to recover from failure and continue to function.

**Q131.** What is disaster recovery?
**A:** Plans and tools to restore systems and data after a major outage.

**Q132.** Which Azure service replicates VMs to another region for disaster recovery?
**A:** Azure Site Recovery.

**Q133.** Which Azure service backs up VMs and data?
**A:** Azure Backup.

**Q134.** What is predictability in the cloud?
**A:** Being able to forecast performance and cost.

**Q135.** What is performance predictability?
**A:** Keeping consistent performance through autoscaling, load balancing, and high availability.

**Q136.** What is cost predictability?
**A:** Forecasting and controlling spend using tools like the pricing calculator, budgets, and Cost Management.

**Q137.** Which tool helps forecast cost before deploying?
**A:** The Azure pricing calculator.

**Q138.** Which tool helps track and set alerts on real spend?
**A:** Microsoft Cost Management with budgets.

**Q139.** What does a load balancer contribute to predictability?
**A:** It distributes traffic evenly so no single instance is overwhelmed.

**Q140.** What is a "single point of failure"?
**A:** One component whose failure takes down the whole system.

**Q141.** How do you remove single points of failure in Azure?
**A:** Add redundant instances across zones or regions.

**Q142.** How do region pairs help reliability?
**A:** They give you a secondary region with prioritized recovery and sequential updates.

**Q143.** How do availability zones help reliability?
**A:** They isolate failures to one physical zone with independent power, cooling, and networking.

**Q144.** Why is Azure's global footprint good for reliability?
**A:** You can deploy close to users and in multiple regions for failover.

**Q145.** A company wants its website to keep running even if one datacenter goes down. What benefit is this?
**A:** Reliability (high availability).

**Q146.** A company wants to know its monthly spend before launching. What benefit does the pricing calculator support?
**A:** Predictability (cost).

**Q147.** Is predictability only about cost?
**A:** No. It also covers performance.

---

## 2.3 Security and Governance

**Q148.** How does the cloud provide security benefits?
**A:** Providers invest heavily in physical security, compliance certifications, encryption, and threat monitoring.

**Q149.** What is governance in the cloud?
**A:** Rules, policies, and controls that keep resources compliant, secure, and cost-managed.

**Q150.** Which Azure service enforces organizational rules on resources?
**A:** Azure Policy.

**Q151.** Which Azure feature prevents accidental deletion or modification of resources?
**A:** Resource locks.

**Q152.** Which Azure feature controls who can do what to resources?
**A:** Azure role-based access control (RBAC).

**Q153.** Which service gives data governance across your data estate?
**A:** Microsoft Purview.

**Q154.** What is compliance?
**A:** Meeting legal, regulatory, and industry standards.

**Q155.** Where can you find Microsoft's compliance documents and audit reports?
**A:** The Service Trust Portal.

**Q156.** Does using Azure automatically make your company compliant?
**A:** No. Azure provides compliant infrastructure, but you must configure and use it correctly.

**Q157.** What is encryption at rest?
**A:** Protecting stored data by encrypting it on disk.

**Q158.** What is encryption in transit?
**A:** Protecting data moving across networks, for example with TLS.

**Q159.** Which Azure service provides security recommendations and threat protection?
**A:** Microsoft Defender for Cloud.

**Q160.** Which Azure service stores secrets, keys, and certificates?
**A:** Azure Key Vault.

**Q161.** Which Azure service protects against distributed denial-of-service attacks?
**A:** Azure DDoS Protection.

**Q162.** What does it mean for a cloud to have "defense in depth"?
**A:** Multiple layers of security so that if one fails, others still protect.

**Q163.** Which tag-based practice helps with governance and cost allocation?
**A:** Tagging resources with metadata such as department or environment.

**Q164.** Why is cloud governance more important as you scale?
**A:** More resources and users create more risk, cost sprawl, and compliance exposure.

**Q165.** What is a security baseline?
**A:** A minimum, standard security configuration applied consistently.

**Q166.** Name a governance benefit of management groups.
**A:** Applying policies and RBAC to many subscriptions at once.

**Q167.** What does the Azure Security Benchmark / Microsoft cloud security benchmark provide?
**A:** Best-practice security controls and guidance for Azure.

---

## 2.4 Manageability

**Q168.** What is manageability in the cloud?
**A:** How easily you can manage and monitor the cloud: management of the cloud and management in the cloud.

**Q169.** What is "management of the cloud"?
**A:** Features like autoscaling, templates, and monitoring that manage resources automatically.

**Q170.** What is "management in the cloud"?
**A:** The ways you interact with resources: portal, CLI, PowerShell, APIs.

**Q171.** Name two ways to deploy resources automatically.
**A:** ARM templates (or Bicep) and scripts using CLI or PowerShell.

**Q172.** Which Azure tool monitors metrics and logs?
**A:** Azure Monitor.

**Q173.** Which Azure tool gives personalized best-practice recommendations?
**A:** Azure Advisor.

**Q174.** What is a benefit of manageability for large environments?
**A:** Consistency, automation, and less manual error.

**Q175.** How does autoscale support manageability?
**A:** It adjusts capacity without human intervention.

**Q176.** How do templates support manageability?
**A:** They make deployments repeatable and consistent.

**Q177.** Which tool can you use to manage Azure from a browser without installing software?
**A:** Azure Cloud Shell (or the Azure portal).

**Q178.** Which interface is a web-based GUI for managing Azure?
**A:** The Azure portal.

**Q179.** What is the benefit of APIs in cloud management?
**A:** They let you automate and integrate management tasks programmatically.

**Q180.** Does management in the cloud require physical access to hardware?
**A:** No.

---

## 2.5 Infrastructure as a Service (IaaS)

**Q181.** What is IaaS?
**A:** The most flexible cloud service type: you rent virtualized infrastructure (VMs, storage, networks) and manage the OS and above.

**Q182.** What does the provider manage in IaaS?
**A:** Physical datacenter, hardware, network, and the virtualization layer.

**Q183.** What does the customer manage in IaaS?
**A:** Operating system, patches, middleware, runtime, apps, and data.

**Q184.** Name an Azure IaaS service.
**A:** Azure Virtual Machines (also Azure Virtual Network and Azure Storage disks).

**Q185.** Which service type gives the most control over the environment?
**A:** IaaS.

**Q186.** Which service type needs the most customer management?
**A:** IaaS.

**Q187.** Give a use case for IaaS.
**A:** Lift-and-shift migration of an existing app, test/dev environments, or hosting apps needing custom OS configuration.

**Q188.** Who is responsible for backups in IaaS VMs?
**A:** The customer.

**Q189.** A company needs a specific OS version and custom drivers. Which service type?
**A:** IaaS.

**Q190.** Is Azure Blob Storage IaaS, PaaS, or SaaS?
**A:** It is a platform service (PaaS-like), though often grouped as infrastructure storage.

**Q191.** What is a downside of IaaS?
**A:** More administrative overhead, since you patch and manage the OS.

---

## 2.6 Platform as a Service (PaaS)

**Q192.** What is PaaS?
**A:** A managed platform for building and deploying apps where the provider manages OS, runtime, and infrastructure.

**Q193.** What does the customer manage in PaaS?
**A:** Applications and data.

**Q194.** Name Azure PaaS services.
**A:** Azure App Service, Azure SQL Database, Azure Functions, and Azure Cosmos DB.

**Q195.** Give a use case for PaaS.
**A:** Developing and hosting a web app without managing servers.

**Q196.** Which service type lets developers focus on code instead of infrastructure?
**A:** PaaS.

**Q197.** Who patches the OS in PaaS?
**A:** The provider.

**Q198.** What is a benefit of PaaS?
**A:** Faster development, built-in scaling, and less maintenance.

**Q199.** What is a drawback of PaaS?
**A:** Less control over the underlying OS and environment.

**Q200.** A team wants a managed database without handling the OS or database engine patching. Which service type?
**A:** PaaS (for example Azure SQL Database).

**Q201.** Is Azure SQL Managed Instance IaaS or PaaS?
**A:** PaaS.

**Q202.** Is SQL Server installed on an Azure VM IaaS or PaaS?
**A:** IaaS.

---

## 2.7 Software as a Service (SaaS)

**Q203.** What is SaaS?
**A:** Ready-to-use software delivered over the internet, fully managed by the provider.

**Q204.** What does the customer manage in SaaS?
**A:** Their data, users, access, and configuration.

**Q205.** Name examples of SaaS from Microsoft.
**A:** Microsoft 365, Dynamics 365, and Outlook.com.

**Q206.** Which service type needs the least customer management?
**A:** SaaS.

**Q207.** Give a use case for SaaS.
**A:** Email, collaboration, or CRM that you use without building or hosting anything.

**Q208.** What is the main benefit of SaaS?
**A:** Quick start, no maintenance, and subscription pricing.

**Q209.** What is a drawback of SaaS?
**A:** Limited customization and dependence on the provider.

**Q210.** A company wants employees to use email and Office apps with no servers to manage. Which type?
**A:** SaaS.

**Q211.** How is SaaS usually paid for?
**A:** Subscription (per user per month or per usage).

---

## 2.8 Choosing the Right Service Type

**Q212.** Rank IaaS, PaaS, SaaS from most customer control to least.
**A:** IaaS, then PaaS, then SaaS.

**Q213.** Rank them from most provider responsibility to least.
**A:** SaaS, PaaS, IaaS.

**Q214.** Which type is best when you need to run legacy software that requires a custom OS?
**A:** IaaS.

**Q215.** Which type is best when building a new web app and you want to avoid server maintenance?
**A:** PaaS.

**Q216.** Which type is best when you need standard business software, such as email?
**A:** SaaS.

**Q217.** Azure Virtual Machines: IaaS, PaaS, or SaaS?
**A:** IaaS.

**Q218.** Azure App Service: IaaS, PaaS, or SaaS?
**A:** PaaS.

**Q219.** Microsoft Teams: IaaS, PaaS, or SaaS?
**A:** SaaS.

**Q220.** Azure Kubernetes Service: IaaS, PaaS, or SaaS?
**A:** PaaS (a managed container orchestration platform).

**Q221.** Azure Virtual Network: IaaS, PaaS, or SaaS?
**A:** IaaS.

**Q222.** Azure Functions: IaaS, PaaS, or SaaS?
**A:** PaaS (serverless).

**Q223.** Azure Cosmos DB: IaaS, PaaS, or SaaS?
**A:** PaaS.

**Q224.** Dynamics 365: IaaS, PaaS, or SaaS?
**A:** SaaS.

**Q225.** Which service types are you responsible for the OS in?
**A:** IaaS only (and on-premises).

**Q226.** A developer wants to deploy code and not manage VMs. Which type is the best fit?
**A:** PaaS.

**Q227.** A company wants maximum flexibility and is willing to manage the OS. Which type?
**A:** IaaS.

**Q228.** A company wants to cut IT admin work as much as possible for productivity tools. Which type?
**A:** SaaS.

**Q229.** Which type usually costs the most administrative effort over time?
**A:** IaaS.
