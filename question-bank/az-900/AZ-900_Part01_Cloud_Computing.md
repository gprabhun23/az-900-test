# Part 01 — Cloud Computing (Skill Group 1: Describe Cloud Concepts, 25–30%)

**Covers:** define cloud computing · shared responsibility model · public/private/hybrid · use cases · consumption-based model · pricing models · serverless

---

## 1.1 Defining Cloud Computing

**Q1.** What is cloud computing?
**A:** Delivering computing services (servers, storage, databases, networking, software, analytics) over the internet, usually pay-as-you-go.

**Q2.** What is the "cloud" physically?
**A:** A global network of datacenters full of servers, storage, and networking owned and run by a provider.

**Q3.** Who owns and maintains the physical hardware in a public cloud?
**A:** The cloud provider (for example Microsoft).

**Q4.** Name the main categories of services you can get from the cloud.
**A:** Compute, storage, networking, databases, analytics, AI, IoT, and software.

**Q5.** What is virtualization and why does it matter for cloud?
**A:** Software that splits one physical server into many virtual machines. It lets providers share hardware efficiently among many customers.

**Q6.** What is a datacenter?
**A:** A physical facility that houses servers, storage, and networking with power, cooling, and security.

**Q7.** What does "on-demand self-service" mean?
**A:** You can provision resources yourself, instantly, without calling the provider.

**Q8.** What does "broad network access" mean?
**A:** Cloud services are reachable over the network from many device types (laptop, phone, tablet).

**Q9.** What does "resource pooling" (multitenancy) mean?
**A:** The provider shares the same physical resources among many customers while keeping each customer's data isolated.

**Q10.** What does "rapid elasticity" mean?
**A:** Resources can scale out and in quickly to match demand.

**Q11.** What does "measured service" mean?
**A:** Usage is metered, so you are billed for what you actually consume.

**Q12.** What is the difference between cloud computing and traditional on-premises IT?
**A:** On-premises means you buy and run everything yourself. Cloud means you rent services from a provider and pay for use.

**Q13.** What is an "on-premises" datacenter?
**A:** A datacenter owned, housed, and operated by your own organization.

**Q14.** Which expense type is buying your own servers: CapEx or OpEx?
**A:** CapEx (capital expenditure), a large upfront purchase.

**Q15.** Which expense type is paying a monthly cloud bill: CapEx or OpEx?
**A:** OpEx (operational expenditure), paid as you use.

**Q16.** What is CapEx?
**A:** Up-front spending on physical infrastructure that is depreciated over time.

**Q17.** What is OpEx?
**A:** Spending on services as you consume them, with the cost deducted in the same year.

**Q18.** Why do startups often prefer OpEx and the cloud?
**A:** No large upfront investment, so they can start small and grow.

**Q19.** A company wants to avoid buying servers for a short project. Which model fits?
**A:** Cloud (OpEx, pay-as-you-go).

**Q20.** Is cloud computing always cheaper than on-premises?
**A:** No. It often lowers cost, but poorly managed cloud usage can cost more. The real benefit is pay-for-use and flexibility.

**Q21.** What is "lift and shift"?
**A:** Moving an existing workload to the cloud with minimal changes.

**Q22.** What is "cloud-native"?
**A:** Apps designed from the start to use cloud features such as microservices, containers, and autoscaling.

**Q23.** Name three advantages of cloud over on-premises.
**A:** No upfront hardware cost, fast scaling, and the provider handles hardware maintenance.

---

## 1.2 Shared Responsibility Model

**Q24.** What is the shared responsibility model?
**A:** It defines which security and operational tasks the cloud provider handles and which the customer handles.

**Q25.** Who is always responsible for the physical datacenter in a public cloud?
**A:** The cloud provider.

**Q26.** Who is always responsible for the physical network?
**A:** The cloud provider.

**Q27.** Who is always responsible for physical hosts?
**A:** The cloud provider.

**Q28.** Who is always responsible for customer data?
**A:** The customer.

**Q29.** Who is always responsible for user accounts and identities?
**A:** The customer.

**Q30.** Who is always responsible for managing devices and endpoints?
**A:** The customer.

**Q31.** Who is always responsible for access management (who can do what)?
**A:** The customer.

**Q32.** Which responsibilities vary by service type?
**A:** Operating system, network controls, applications, and identity/directory infrastructure.

**Q33.** In IaaS, who patches the guest operating system?
**A:** The customer.

**Q34.** In PaaS, who patches the operating system?
**A:** The provider.

**Q35.** In SaaS, who manages the application itself?
**A:** The provider.

**Q36.** In on-premises, who is responsible for everything?
**A:** The customer.

**Q37.** In SaaS, what is the customer still responsible for?
**A:** Their data, devices, accounts, and identities.

**Q38.** Moving from on-premises to IaaS to PaaS to SaaS, what happens to the customer's responsibilities?
**A:** They decrease, and the provider takes on more.

**Q39.** Memory tip: which layers are never moved off the customer, in any model?
**A:** Information and data, devices, and accounts/identities.

**Q40.** A user's account is hacked because of a weak password in a SaaS app. Whose responsibility?
**A:** The customer (identity and access management).

**Q41.** A fire destroys a Microsoft datacenter rack. Whose responsibility is physical protection?
**A:** Microsoft's.

**Q42.** In a VM you created, who configures the firewall inside the guest OS?
**A:** The customer.

**Q43.** In Azure SQL Database (PaaS), who handles database engine patching?
**A:** Microsoft.

**Q44.** In Azure SQL Database, who is responsible for what data is stored and who can access it?
**A:** The customer.

**Q45.** In Microsoft 365 (SaaS), who is responsible for the datacenter hardware?
**A:** Microsoft.

**Q46.** True or false: using the cloud transfers all security responsibility to the provider.
**A:** False. Security is shared; data, identities, and access always stay with the customer.

**Q47.** In a private cloud you own, who is responsible for the physical hosts?
**A:** Your organization.

---

## 1.3 Cloud Models: Public, Private, Hybrid

**Q48.** What is a public cloud?
**A:** Cloud services owned and operated by a provider and delivered over the internet to multiple customers.

**Q49.** Who owns the hardware in a public cloud?
**A:** The cloud provider.

**Q50.** Is Azure a public, private, or hybrid cloud?
**A:** Azure is a public cloud, though it can be used to build hybrid solutions.

**Q51.** Name two benefits of the public cloud.
**A:** No capital expense, and high scalability with pay-as-you-go pricing.

**Q52.** What is a private cloud?
**A:** Cloud resources used exclusively by one organization, hosted on-premises or by a third party.

**Q53.** Name a benefit of a private cloud.
**A:** Greater control and the ability to meet strict security or compliance needs.

**Q54.** Name a drawback of a private cloud.
**A:** The organization pays for hardware and maintenance (CapEx), and scaling is limited by owned capacity.

**Q55.** What is a hybrid cloud?
**A:** A combination of public and private (or on-premises) clouds that work together.

**Q56.** Name a benefit of the hybrid cloud.
**A:** Flexibility: keep sensitive data on-premises while using the public cloud for scale.

**Q57.** Which cloud model gives the most flexibility to keep some workloads on-premises?
**A:** Hybrid.

**Q58.** What is multi-cloud?
**A:** Using services from more than one public cloud provider.

**Q59.** What is "cloud bursting"?
**A:** Running on-premises normally and temporarily using the public cloud when demand spikes.

**Q60.** A government agency must keep citizen data in its own datacenter but wants extra web capacity in Azure. Which model?
**A:** Hybrid cloud.

**Q61.** A startup with no datacenter wants the lowest upfront cost. Which model?
**A:** Public cloud.

**Q62.** A bank has strict regulations requiring complete control of hardware. Which model best fits?
**A:** Private cloud.

**Q63.** Which model has the highest upfront cost?
**A:** Private cloud (on-premises hardware).

**Q64.** Which cloud model offers the fastest scaling without buying hardware?
**A:** Public cloud.

**Q65.** What Azure service extends Azure management to on-premises and other clouds?
**A:** Azure Arc.

**Q66.** What is Azure Stack / Azure Local used for in hybrid scenarios?
**A:** Running Azure-consistent services in your own datacenter or at the edge.

**Q67.** Which model do you choose when you need to meet data residency rules but also want cloud services?
**A:** Hybrid cloud (sensitive data local, other workloads in public cloud).

---

## 1.4 Consumption-Based Model and Pricing Models

**Q68.** What is the consumption-based model?
**A:** You pay only for the resources you use, with no upfront cost.

**Q69.** What are the benefits of the consumption-based model?
**A:** No upfront cost, no wasted capacity, and the ability to stop paying when you stop using.

**Q70.** What happens to your cost when you stop and deallocate a VM?
**A:** Compute charges stop (storage charges continue).

**Q71.** What is pay-as-you-go pricing?
**A:** You pay per second, minute, or hour for what you use with no commitment.

**Q72.** What is a reserved instance (reservation)?
**A:** A commitment to use specific resources for 1 or 3 years in exchange for a significant discount.

**Q73.** Which pricing option offers the biggest discount for steady, predictable workloads?
**A:** Reservations (1 or 3 year).

**Q74.** What are Azure Spot VMs?
**A:** Unused Azure capacity sold at deep discounts that Azure can reclaim when it needs capacity.

**Q75.** Which workloads suit Spot VMs?
**A:** Interruptible ones: batch jobs, dev/test, and stateless processing.

**Q76.** What is an Azure savings plan for compute?
**A:** A commitment to spend a fixed hourly amount for 1 or 3 years in exchange for discounted rates across eligible compute.

**Q77.** What is Azure Hybrid Benefit?
**A:** A licensing benefit that lets you use existing on-premises Windows Server or SQL Server licenses (with Software Assurance) on Azure to cut costs.

**Q78.** What do you need to use Azure Hybrid Benefit?
**A:** Eligible licenses with active Software Assurance or qualifying subscriptions.

**Q79.** Compare reserved vs pay-as-you-go flexibility.
**A:** Pay-as-you-go is the most flexible but costs more. Reservations cost less but require commitment.

**Q80.** Why is pay-as-you-go ideal for unpredictable workloads?
**A:** You are not locked in and pay only for what you consume.

**Q81.** A workload runs 24/7 for the next three years. Best pricing choice?
**A:** A 3-year reservation or savings plan.

**Q82.** What happens if a Spot VM's price exceeds your max price or Azure needs capacity?
**A:** The VM can be evicted (stopped or deleted).

**Q83.** Which is cheaper per hour for a steady workload: pay-as-you-go or a reservation?
**A:** A reservation.

**Q84.** True or false: you can mix pricing models in the same subscription.
**A:** True.

**Q85.** Does a reservation require upfront payment?
**A:** It can be paid upfront or monthly; the commitment is the key point.

**Q86.** What is the pricing model for a serverless function in the Consumption plan?
**A:** Pay per execution and resource consumption.

**Q87.** Does the consumption-based model help forecast cost?
**A:** Not directly. Cost varies with usage, so use budgets and the pricing calculator to estimate.

---

## 1.5 Serverless

**Q88.** What is serverless computing?
**A:** A model where the provider manages the servers, and you just run code or workflows that scale automatically and are billed per execution.

**Q89.** Do servers exist in serverless?
**A:** Yes, but you do not manage them.

**Q90.** Name two Azure serverless services.
**A:** Azure Functions and Azure Logic Apps.

**Q91.** What is Azure Logic Apps?
**A:** A serverless workflow service that automates and integrates apps with a visual designer and connectors.

**Q92.** How is serverless billed?
**A:** Based on executions and resources consumed, not idle time.

**Q93.** What are the main benefits of serverless?
**A:** No server management, automatic scaling, and pay only when code runs.

**Q94.** Which type of workload suits serverless?
**A:** Event-driven, short-running, or spiky workloads (for example processing an uploaded file).

**Q95.** What triggers an Azure Function?
**A:** An event such as an HTTP request, a timer, a queue message, or a blob upload.

**Q96.** Which is more hands-off: a VM or a serverless function?
**A:** The serverless function.

**Q97.** What does "scale to zero" mean?
**A:** When no requests arrive, no instances run and you pay nothing for compute.

**Q98.** What is a drawback of serverless?
**A:** Less control over the environment, and possible cold-start latency.

**Q99.** Is serverless IaaS, PaaS, or SaaS?
**A:** It is usually considered PaaS-like (an abstraction beyond PaaS).

**Q100.** An app must resize an image each time a photo is uploaded. Best compute option?
**A:** Azure Functions with a blob trigger.

**Q101.** Name a serverless database offering in Azure.
**A:** Azure SQL Database serverless tier, or Azure Cosmos DB serverless.
