# Part 08 — Cost Management in Azure (Skill Group 3: Describe Azure Management and Governance, 30–35%)

**Covers:** factors affecting cost · pricing calculator · Microsoft Cost Management · tags · cost-saving options

---

## 8.1 Factors That Affect Costs

**Q829.** Name the main factors that affect Azure costs.
**A:** Resource type, consumption, maintenance, geography (region), network traffic, subscription type, and Azure Marketplace.

**Q830.** How does resource type affect cost?
**A:** Each resource type has its own meters and pricing, and size or tier changes the price.

**Q831.** How does consumption affect cost?
**A:** You pay for what you use, so more usage means more cost; reservations can lower rates.

**Q832.** How does maintenance affect cost?
**A:** Maintenance, monitoring, and administration of resources add cost, especially in IaaS.

**Q833.** How does geography affect cost?
**A:** The same resource can have different prices in different regions.

**Q834.** How does network traffic affect cost?
**A:** Inbound data is free, outbound data (egress) is charged beyond a free allowance.

**Q835.** Is inbound data transfer to Azure free?
**A:** Yes.

**Q836.** Are data transfers between regions charged?
**A:** Yes, data leaving a region is charged.

**Q837.** How does subscription type affect cost?
**A:** Free, pay-as-you-go, Enterprise Agreement, and CSP can have different discounts and terms.

**Q838.** How does Azure Marketplace affect cost?
**A:** Third-party solutions have their own pricing and may add licensing charges.

**Q839.** What is a meter in Azure billing?
**A:** A unit of measure used to track resource usage, such as VM hours or GB stored.

**Q840.** Does a larger VM size cost more?
**A:** Yes.

**Q841.** Does a Premium SSD cost more than Standard HDD?
**A:** Yes.

**Q842.** Why can idle resources still cost money?
**A:** Many resources (disks, public IPs, gateways) bill even when not in use.

**Q843.** Which VM state stops compute billing?
**A:** Stopped (deallocated).

**Q844.** Why is deleting unused resources a cost saver?
**A:** Unused resources continue to bill until removed.

**Q845.** Does moving a workload to a cheaper region always save money?
**A:** Not always. Consider latency, residency, and data transfer costs.

**Q846.** How do licensing costs affect VM price?
**A:** Windows and SQL Server licenses add cost unless you use Azure Hybrid Benefit.

**Q847.** How does choosing PaaS vs IaaS affect cost?
**A:** PaaS often lowers management cost, while IaaS needs more admin effort.

**Q848.** Can support plans add cost?
**A:** Yes, paid support plans are an additional charge.

---

## 8.2 Ways to Reduce Costs

**Q849.** Name ways to lower Azure costs.
**A:** Reservations, savings plans, Azure Hybrid Benefit, Spot VMs, right-sizing, autoscale, deleting unused resources, and storage tiers.

**Q850.** What is right-sizing?
**A:** Matching resource size to actual need to avoid overpaying for unused capacity.

**Q851.** How does autoscale reduce costs?
**A:** It removes instances when demand drops.

**Q852.** How do reservations reduce costs?
**A:** A 1- or 3-year commitment brings a lower rate.

**Q853.** How does Azure Hybrid Benefit reduce costs?
**A:** It lets you apply existing Windows Server or SQL Server licenses to Azure.

**Q854.** How do Spot VMs reduce costs?
**A:** They use spare capacity at deep discounts.

**Q855.** How can you reduce storage cost?
**A:** Move rarely used data to Cool, Cold, or Archive tiers.

**Q856.** How can you reduce dev/test costs?
**A:** Shut down VMs when not in use and use dev/test pricing.

**Q857.** What is Azure Dev/Test pricing?
**A:** Discounted rates for non-production workloads on eligible subscriptions.

**Q858.** Which tool recommends underused VMs to resize or shut down?
**A:** Azure Advisor.

**Q859.** What are free-tier options in Azure?
**A:** A free account with credits, 12 months of free popular services, and always-free services.

**Q860.** What is auto-shutdown for VMs?
**A:** A schedule that automatically stops a VM at a set time to save cost.

**Q861.** What is a savings plan good for?
**A:** Flexible discounts across compute services for a committed hourly spend.

**Q862.** Reservation or savings plan: more flexible across services?
**A:** Savings plan.

**Q863.** Reservation or savings plan: usually the deepest discount for a specific resource?
**A:** Reservation.

**Q864.** Which resources can be reserved?
**A:** VMs, storage, databases, and many other services.

**Q865.** Can reservations be exchanged or refunded?
**A:** Some terms allow exchange or limited cancellation (check current rules).

---

## 8.3 Azure Pricing Calculator

**Q866.** What is the Azure pricing calculator?
**A:** A free web tool that estimates the cost of Azure services before you deploy.

**Q867.** When do you use the pricing calculator?
**A:** Before deployment, to plan and estimate future costs.

**Q868.** Can the pricing calculator compare configurations?
**A:** Yes, you can build and adjust multiple scenarios.

**Q869.** Can you export a pricing calculator estimate?
**A:** Yes, to Excel or share by link.

**Q870.** Does the pricing calculator show your actual current spend?
**A:** No. Use Cost Management for actual spend.

**Q871.** What can you set in the calculator?
**A:** Region, size, tier, quantity, running hours, and pricing options.

**Q872.** Can you include reservations and Hybrid Benefit in the calculator?
**A:** Yes.

**Q873.** Is the pricing calculator specific to your account?
**A:** It can reflect your own pricing if signed in, but it is an estimate tool, not a bill.

**Q874.** Which tool answers "how much will this cost if I deploy it"?
**A:** The pricing calculator.

**Q875.** Which older tool compares on-premises vs Azure costs to build a business case?
**A:** The Total Cost of Ownership (TCO) calculator (older exam versions; now less emphasized).

**Q876.** What is TCO?
**A:** Total cost of ownership: all direct and indirect costs of owning and running systems over time.

**Q877.** What costs does TCO include for on-premises?
**A:** Hardware, software licenses, electricity, datacenter space, networking, and IT labor.

---

## 8.4 Microsoft Cost Management and Billing

**Q878.** What is Microsoft Cost Management?
**A:** A set of tools to monitor, allocate, and optimize your Azure spend.

**Q879.** What can cost analysis show?
**A:** Spending by resource, resource group, tag, service, or time.

**Q880.** What is a budget?
**A:** A spending limit threshold you set for a scope.

**Q881.** Does a budget stop resources when the limit is hit?
**A:** No. It sends alerts (and can trigger actions) but does not stop resources by default.

**Q882.** What are cost alerts?
**A:** Notifications when spending reaches thresholds, anomalies, or budgets.

**Q883.** Can you view costs across multiple subscriptions?
**A:** Yes, at management group or billing account scope.

**Q884.** What is cost allocation?
**A:** Splitting shared costs across teams or projects.

**Q885.** Can you export cost data?
**A:** Yes, to a storage account on a schedule.

**Q886.** What are Cost Management recommendations?
**A:** Suggestions to cut spend, often from Azure Advisor.

**Q887.** Which tool shows invoices and payment methods?
**A:** Cost Management + Billing.

**Q888.** Can Cost Management forecast spending?
**A:** Yes, it projects future costs from usage trends.

**Q889.** Which tool detects unusual cost spikes?
**A:** Cost anomaly alerts in Cost Management.

**Q890.** Who can view costs?
**A:** Users with appropriate RBAC or billing roles.

**Q891.** Where do you set a spending cap on a free subscription?
**A:** Free accounts have built-in spending limits to avoid surprise charges.

**Q892.** Do budgets help with predictability?
**A:** Yes.

---

## 8.5 Tags

**Q893.** What is a tag in Azure?
**A:** A name-value pair of metadata you attach to resources, resource groups, or subscriptions.

**Q894.** Give examples of tags.
**A:** Environment: Production, Department: Finance, Owner: Alex, CostCenter: 1234.

**Q895.** What are tags used for?
**A:** Organizing resources, cost reporting, automation, and governance.

**Q896.** How do tags help cost management?
**A:** You can filter and group costs by tag in Cost Management.

**Q897.** Do resources inherit tags from their resource group by default?
**A:** No.

**Q898.** How can you make tags apply consistently?
**A:** Use Azure Policy to require or inherit tags.

**Q899.** Is a tag a security boundary?
**A:** No. Tags are metadata, not access control.

**Q900.** Can the same tag be used on many resources?
**A:** Yes.

**Q901.** Are tags case sensitive?
**A:** Tag names are not case-sensitive, but tag values are.

**Q902.** Do tags change how a resource works?
**A:** No.

**Q903.** Can tags be applied through templates and scripts?
**A:** Yes.

**Q904.** Can Azure Policy deny creation of a resource without a required tag?
**A:** Yes.

**Q905.** What is the main limitation of tags with deleted resource groups?
**A:** Tags do not protect resources; deleting the group still deletes everything.

---

## 8.6 Subscriptions, Free Account, and Support

**Q906.** What does an Azure free account include?
**A:** A credit (about $200 for 30 days), 12 months of popular free services, and always-free services.

**Q907.** What happens when the free credit is used up?
**A:** Services are disabled unless you upgrade to pay-as-you-go.

**Q908.** What is pay-as-you-go?
**A:** Billing based on actual usage with no upfront commitment.

**Q909.** What is an Enterprise Agreement?
**A:** A volume licensing agreement for large organizations with committed spend and discounts.

**Q910.** What is a Cloud Solution Provider (CSP)?
**A:** A partner who sells and supports Azure, often handling billing and support.

**Q911.** What is Azure Marketplace?
**A:** A store for third-party and Microsoft software and services to deploy on Azure.

**Q912.** What are the Azure support plan tiers?
**A:** Basic (free), Developer, Standard, Professional Direct, and Unified/Premier-level options.

**Q913.** What is included in Basic support?
**A:** Billing and subscription support, documentation, and Service Health.

**Q914.** Can you open a technical support ticket with Basic support?
**A:** No, not for technical issues.

**Q915.** What is a service credit?
**A:** Compensation for missing an SLA.

**Q916.** What are the stages of the service lifecycle?
**A:** Private preview, public preview, and general availability (GA).

**Q917.** Do preview services have an SLA?
**A:** Generally no.

**Q918.** Is a service in general availability covered by an SLA?
**A:** Yes (for services that offer one).

**Q919.** What is the Azure updates page used for?
**A:** Tracking new features, changes, and retirements.
