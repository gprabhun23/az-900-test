# Part 03 — Core Architectural Components of Azure (Skill Group 2: Describe Azure Architecture and Services, 35–40%)

**Covers:** regions · region pairs · sovereign regions · availability zones · datacenters · resources · resource groups · subscriptions · management groups · hierarchy

---

## 3.1 Azure Regions

**Q230.** What is an Azure region?
**A:** A set of datacenters deployed within a latency-defined perimeter and connected by a dedicated regional low-latency network.

**Q231.** Why do regions exist?
**A:** To let you place resources close to users, meet data residency needs, and add redundancy.

**Q232.** How many Azure regions are there?
**A:** Dozens worldwide (60+). The exact number grows, so focus on the concept.

**Q233.** Name three example Azure regions.
**A:** East US, West Europe, Southeast Asia (also Central India, UK South).

**Q234.** What is a geography?
**A:** A discrete market, usually a country or group of countries, that preserves data residency and compliance boundaries and contains one or more regions.

**Q235.** Why would you choose a region close to your users?
**A:** Lower latency and better performance.

**Q236.** Name factors for choosing a region.
**A:** Latency, data residency/compliance, service availability, and price.

**Q237.** Do all Azure services exist in all regions?
**A:** No. Availability and pricing vary by region.

**Q238.** Does pricing differ between regions?
**A:** Yes, the same resource can cost different amounts in different regions.

**Q239.** Can resources in one resource group be in different regions?
**A:** Yes.

**Q240.** Does the region you pick for a resource group limit where its resources can be?
**A:** No. The resource group location only stores its metadata.

**Q241.** What is data residency?
**A:** The requirement that data be stored in a specific geographic location or country.

**Q242.** What is a "recommended region"?
**A:** A region that provides the broadest range of services and usually supports availability zones.

**Q243.** What is an "alternate region"?
**A:** A region that extends a geography to support specific latency or residency needs, usually with fewer services.

**Q244.** Is the Azure portal itself global?
**A:** Yes, it is a global service, not tied to a single region.

**Q245.** Which is a regional service: a VM or Microsoft Entra ID?
**A:** A VM is regional. Microsoft Entra ID is a global service.

---

## 3.2 Region Pairs

**Q246.** What is a region pair?
**A:** Two Azure regions in the same geography that are linked for disaster recovery and platform updates.

**Q247.** Typically how far apart are paired regions?
**A:** At least 300 miles (about 480 km) where possible.

**Q248.** Why are paired regions far apart?
**A:** To reduce the chance that one disaster hits both.

**Q249.** What happens during a wide-scale outage with region pairs?
**A:** Recovery of one region in each pair is prioritized.

**Q250.** How does Azure apply planned updates across a region pair?
**A:** Sequentially, one region at a time, so both are not down at once.

**Q251.** Which storage redundancy option replicates data to the paired region?
**A:** Geo-redundant storage (GRS) and geo-zone-redundant storage (GZRS).

**Q252.** Are all regions paired?
**A:** Most regions have a pair, but some newer ones rely on availability zones instead.

**Q253.** Give an example of a region pair.
**A:** East US and West US (also North Europe and West Europe). Pairs sit in the same geography.

**Q254.** Can you choose your own region pair?
**A:** No. Pairs are predefined by Microsoft.

**Q255.** Do region pairs stay inside the same geography?
**A:** Yes (with a few exceptions), to respect data residency.

**Q256.** Which benefit does a region pair give for compliance?
**A:** Data stays within the same geography.

**Q257.** What is the main purpose of a region pair?
**A:** Disaster recovery and resilience.

---

## 3.3 Sovereign Regions

**Q258.** What are sovereign regions?
**A:** Isolated Azure instances for specific compliance or legal needs, separate from the main public Azure.

**Q259.** Name two sovereign clouds.
**A:** Azure Government (US) and Azure China (operated by 21Vianet).

**Q260.** Who can use Azure Government?
**A:** US government agencies and their partners.

**Q261.** Who operates Azure in China?
**A:** 21Vianet.

**Q262.** Why would a company use a sovereign region?
**A:** To meet strict regulatory, residency, and compliance requirements.

**Q263.** Are sovereign regions connected to the global Azure?
**A:** They are physically and logically isolated from the public Azure instance.

**Q264.** Do you need a separate account to use Azure Government?
**A:** Yes, separate accounts and subscriptions.

**Q265.** Is Azure Government available to any business?
**A:** No. It is restricted to eligible customers.

---

## 3.4 Availability Zones

**Q266.** What is an availability zone?
**A:** A physically separate location within an Azure region, with independent power, cooling, and networking.

**Q267.** How many zones does an AZ-enabled region have?
**A:** At least three.

**Q268.** What does one availability zone contain?
**A:** One or more datacenters.

**Q269.** What do availability zones protect against?
**A:** Datacenter-level failures within a region.

**Q270.** Do all regions support availability zones?
**A:** No, only enabled regions.

**Q271.** What is a zonal service?
**A:** A resource you pin to a specific zone, such as a VM.

**Q272.** What is a zone-redundant service?
**A:** A service replicated across zones automatically, such as zone-redundant storage.

**Q273.** What is a non-regional (always-available) service?
**A:** A global service resilient to zone and region failures.

**Q274.** Which SLA do VMs in two or more availability zones get?
**A:** 99.99%.

**Q275.** Which SLA does a single VM with premium SSD get?
**A:** 99.9%.

**Q276.** Which SLA does an availability set offer?
**A:** 99.95%.

**Q277.** Which provides higher protection: availability zone or availability set?
**A:** Availability zone (protects against datacenter-level failure).

**Q278.** Is an availability zone protection against a whole region outage?
**A:** No. For that, use multiple regions.

**Q279.** What's the difference between zone-redundant and region-redundant?
**A:** Zone-redundant spans zones inside one region. Region-redundant spans regions.

**Q280.** Why are zones in a region connected by a low-latency network?
**A:** So data can replicate synchronously between zones with little delay.

**Q281.** Name a service you can deploy as zone-redundant.
**A:** Zone-redundant storage (ZRS), zone-redundant load balancer, and zone-redundant VM Scale Sets.

---

## 3.5 Azure Datacenters

**Q282.** What is an Azure datacenter?
**A:** A physical facility with servers, storage, networking, power, and cooling.

**Q283.** Who runs Azure datacenters?
**A:** Microsoft.

**Q284.** Can customers visit Azure datacenters?
**A:** No. Physical access is tightly restricted.

**Q285.** What physical security layers protect datacenters?
**A:** Perimeter fencing, security staff, cameras, biometric access, and secure disposal of drives.

**Q286.** Who is responsible for datacenter physical security?
**A:** Microsoft.

**Q287.** How do datacenters connect to each other?
**A:** Through Microsoft's global private fiber network (the backbone).

**Q288.** What is Microsoft's global network (backbone) used for?
**A:** Fast, secure traffic between regions and edge locations without using the public internet.

**Q289.** What are edge locations / points of presence?
**A:** Sites close to users that speed up content delivery and network entry.

**Q290.** Does Microsoft commit to sustainability in datacenters?
**A:** Yes, with goals around renewable energy and water use. (Know that sustainability is a stated design goal.)

**Q291.** Are your VMs tied to a specific server for life?
**A:** No. Virtualization lets Azure move workloads between hosts for maintenance.

---

## 3.6 Resources and Resource Groups

**Q292.** What is an Azure resource?
**A:** A manageable item you create in Azure, such as a VM, storage account, or virtual network.

**Q293.** What is a resource group?
**A:** A logical container that holds related Azure resources.

**Q294.** Can a resource belong to more than one resource group?
**A:** No, only one at a time.

**Q295.** Can resource groups be nested?
**A:** No.

**Q296.** What happens when you delete a resource group?
**A:** All the resources inside it are deleted.

**Q297.** Does a resource group have a region?
**A:** Yes, a location where its metadata is stored.

**Q298.** Can you move a resource between resource groups?
**A:** Yes, for most resource types.

**Q299.** How can you group resources for easy management?
**A:** By lifecycle, project, department, or environment (dev, test, prod).

**Q300.** Do resources in different resource groups communicate?
**A:** Yes. Groups are logical, not network boundaries.

**Q301.** Can you apply RBAC to a resource group?
**A:** Yes, and it is inherited by the resources inside.

**Q302.** Can you apply a lock to a resource group?
**A:** Yes, and child resources inherit it.

**Q303.** Can you apply a policy to a resource group?
**A:** Yes.

**Q304.** Can you create a resource without a resource group?
**A:** No. Every resource must be in one.

**Q305.** What is a good practice for grouping resources?
**A:** Put resources that share the same lifecycle together.

**Q306.** What is a resource ID?
**A:** A unique identifier path for a resource including subscription, resource group, provider, and name.

**Q307.** What is a resource provider?
**A:** A service that supplies resource types, for example Microsoft.Compute or Microsoft.Storage.

**Q308.** What are the typical resources needed for a web app?
**A:** An App Service plan, the web app, and possibly a database and storage account.

---

## 3.7 Subscriptions

**Q309.** What is an Azure subscription?
**A:** A unit of management, billing, and scale that groups resources and links to an account for payment.

**Q310.** A subscription is a boundary for what two things?
**A:** Billing and access control.

**Q311.** Can an organization have multiple subscriptions?
**A:** Yes.

**Q312.** Why use multiple subscriptions?
**A:** To separate environments, departments, billing, or to avoid service limits.

**Q313.** Does each subscription have service limits (quotas)?
**A:** Yes.

**Q314.** Can one Microsoft Entra tenant have many subscriptions?
**A:** Yes.

**Q315.** Can a subscription trust more than one tenant?
**A:** No. A subscription trusts a single tenant.

**Q316.** Which subscription type gives free credit to new users?
**A:** The Azure free account.

**Q317.** What do subscriptions use to bill you?
**A:** Usage of resources, shown on monthly invoices.

**Q318.** Can you apply RBAC at subscription scope?
**A:** Yes, and it is inherited by all resource groups and resources inside.

**Q319.** What is an Azure account?
**A:** The identity used to sign in and create subscriptions.

**Q320.** Can you create resources without a subscription?
**A:** No.

**Q321.** Which scope is higher: resource group or subscription?
**A:** Subscription.

**Q322.** Can you move resources between subscriptions?
**A:** Yes, for most resource types.

**Q323.** Can you have different billing boundaries within one subscription?
**A:** Not directly; use tags for cost reporting or separate subscriptions for separate bills.

---

## 3.8 Management Groups

**Q324.** What is a management group?
**A:** A container above subscriptions that lets you manage access, policy, and compliance across many subscriptions.

**Q325.** Why use management groups?
**A:** To apply policies and RBAC consistently to many subscriptions at once.

**Q326.** How many levels of management group hierarchy are supported?
**A:** Up to six levels (not counting the tenant root or the subscription level).

**Q327.** What is the root management group?
**A:** The top-level group (tenant root group) that all others and all subscriptions belong to.

**Q328.** Can a subscription belong to more than one management group?
**A:** No, only one.

**Q329.** Can a management group have a parent?
**A:** Yes, except the root group.

**Q330.** What do child scopes inherit from a management group?
**A:** Policies and RBAC role assignments.

**Q331.** Can a management group contain other management groups?
**A:** Yes.

**Q332.** What happens if you apply a policy at a management group?
**A:** It applies to all subscriptions and resources beneath it.

**Q333.** Are management groups for resources or for subscriptions?
**A:** For subscriptions (and other management groups).

**Q334.** Are management groups free to use?
**A:** Yes.

---

## 3.9 The Azure Hierarchy

**Q335.** List the hierarchy from top to bottom.
**A:** Management groups → subscriptions → resource groups → resources.

**Q336.** Where do policies and RBAC assignments flow in the hierarchy?
**A:** Downward from parent to child (inheritance).

**Q337.** Which is the lowest-level scope in the hierarchy?
**A:** An individual resource.

**Q338.** You assign Reader to a user on a subscription. What access do they have on a VM inside?
**A:** Reader (inherited).

**Q339.** You apply a delete lock on a resource group. What happens to a storage account inside?
**A:** It inherits the lock and cannot be deleted.

**Q340.** At which scope would you assign a policy for all company subscriptions?
**A:** The management group (or root group).

**Q341.** At which scope would you assign a role for one project's resources?
**A:** The resource group.

**Q342.** What is a scope?
**A:** The set of resources an assignment (role, policy, lock) applies to.

**Q343.** Does a child scope's assignment affect the parent?
**A:** No. Inheritance only flows down.

**Q344.** What is a Microsoft Entra tenant?
**A:** A dedicated instance of Microsoft Entra ID representing an organization; it sits alongside the hierarchy and provides identities.

**Q345.** What is the relationship between a tenant and subscriptions?
**A:** Subscriptions trust a tenant for authentication; one tenant can have many subscriptions.
