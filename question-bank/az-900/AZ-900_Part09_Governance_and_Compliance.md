# Part 09 — Governance and Compliance Tools (Skill Group 3, continued)

**Covers:** Microsoft Purview · Azure Policy · resource locks · compliance resources

---

## 9.1 Microsoft Purview

**Q920.** What is Microsoft Purview?
**A:** A family of data governance, risk, and compliance solutions that helps you manage and protect data across your whole data estate.

**Q921.** What does "data estate" mean?
**A:** All your data, wherever it lives: on-premises, multicloud, and SaaS.

**Q922.** What are the two big areas of Purview?
**A:** Data governance (discover and manage data) and risk and compliance (protect and meet regulations).

**Q923.** What is the Purview Data Map?
**A:** An automated map of your data sources that scans and captures metadata.

**Q924.** What is the Purview Data Catalog?
**A:** A searchable catalog that helps users find trusted data.

**Q925.** What is data classification?
**A:** Labeling data by type or sensitivity, such as credit card numbers or personal data.

**Q926.** What is data lineage?
**A:** Tracking where data came from and how it moved and changed.

**Q927.** What does Purview help you do about sensitive data?
**A:** Discover it, classify it, label it, and apply protection.

**Q928.** Which service helps you understand where sensitive data is stored?
**A:** Microsoft Purview.

**Q929.** Can Purview scan on-premises SQL Server and other clouds?
**A:** Yes, it supports many sources.

**Q930.** Is Purview focused on access to Azure resources or on data governance?
**A:** Data governance and compliance.

**Q931.** Which service helps respond to data subject requests and compliance obligations?
**A:** Microsoft Purview compliance solutions.

**Q932.** Purview or Azure Policy: finds and classifies sensitive data?
**A:** Purview.

**Q933.** What is a sensitivity label?
**A:** A tag applied to data or documents that drives protection like encryption.

**Q934.** What is data loss prevention (DLP)?
**A:** Rules that stop sensitive data from being shared inappropriately.

**Q935.** What is eDiscovery?
**A:** Finding and exporting electronic data for legal or investigation needs.

---

## 9.2 Azure Policy

**Q936.** What is Azure Policy?
**A:** A service that creates, assigns, and manages rules to make sure resources comply with your standards.

**Q937.** What is the main purpose of Azure Policy?
**A:** Enforce organizational standards and assess compliance at scale.

**Q938.** What is a policy definition?
**A:** A rule that describes a condition and an effect.

**Q939.** What is a policy assignment?
**A:** Applying a policy definition to a scope.

**Q940.** What is an initiative?
**A:** A group of policy definitions treated as one goal, for example a compliance standard.

**Q941.** What is a policy effect?
**A:** The action taken when a resource matches the rule, such as Deny, Audit, Append, Modify, or DeployIfNotExists.

**Q942.** What does the Deny effect do?
**A:** Blocks a non-compliant resource from being created or changed.

**Q943.** What does the Audit effect do?
**A:** Allows the resource but flags it as non-compliant in the report.

**Q944.** What does the Append effect do?
**A:** Adds fields, such as tags, to a resource during creation.

**Q945.** What does DeployIfNotExists do?
**A:** Automatically deploys a related resource if it is missing, such as an extension or setting.

**Q946.** What does the Modify effect do?
**A:** Adds, updates, or removes properties or tags on resources.

**Q947.** At which scopes can a policy be assigned?
**A:** Management group, subscription, resource group (and exclusions at resource level).

**Q948.** Are policies inherited?
**A:** Yes, to child scopes.

**Q949.** Does Azure Policy evaluate existing resources?
**A:** Yes. It reports non-compliant existing resources, and remediation can fix some.

**Q950.** What is a remediation task?
**A:** A task that brings existing non-compliant resources into compliance.

**Q951.** Give examples of common policies.
**A:** Allowed locations, allowed VM sizes, require tags, and enforce HTTPS on storage.

**Q952.** Scenario: you want only West Europe and North Europe used. Which tool?
**A:** Azure Policy (Allowed locations).

**Q953.** Scenario: ensure every resource has a CostCenter tag. Which tool?
**A:** Azure Policy.

**Q954.** Does Azure Policy control user permissions?
**A:** No. RBAC does.

**Q955.** What is the difference between Azure Policy and RBAC?
**A:** Policy is about resource state; RBAC is about user actions.

**Q956.** Can a user with Owner role bypass Azure Policy?
**A:** No. Policy applies regardless of role (unless the resource is excluded).

**Q957.** Does Azure Policy have a compliance dashboard?
**A:** Yes, showing compliant and non-compliant resources.

**Q958.** What language are policy definitions written in?
**A:** JSON.

**Q959.** What are built-in policies?
**A:** Ready-made policy definitions provided by Microsoft.

**Q960.** Can you create custom policies?
**A:** Yes.

**Q961.** What is policy exemption?
**A:** A way to exclude a resource or scope from a policy assignment.

**Q962.** Is Azure Policy free?
**A:** Yes for Azure resources (some Arc and guest configuration features may have charges).

---

## 9.3 Resource Locks

**Q963.** What is a resource lock?
**A:** A setting that prevents accidental deletion or modification of Azure resources.

**Q964.** What are the two lock types?
**A:** CanNotDelete (Delete) and ReadOnly.

**Q965.** What does a CanNotDelete lock allow?
**A:** Reading and modifying the resource, but not deleting it.

**Q966.** What does a ReadOnly lock allow?
**A:** Only reading; no deleting or changing.

**Q967.** At which scopes can you apply locks?
**A:** Subscription, resource group, or resource.

**Q968.** Are locks inherited?
**A:** Yes, child resources inherit locks from parent scopes.

**Q969.** Do locks apply to all users, including Owners?
**A:** Yes.

**Q970.** Who can create or remove locks?
**A:** Users with Owner or User Access Administrator permissions (Microsoft.Authorization/locks).

**Q971.** How do you delete a locked resource?
**A:** Remove the lock first, then delete.

**Q972.** Can a ReadOnly lock on a resource group block creating new resources in it?
**A:** Yes, because it blocks write operations.

**Q973.** Can a ReadOnly lock on a VM stop you from restarting it?
**A:** Yes, in some cases it blocks actions that count as write operations.

**Q974.** Which is more restrictive: CanNotDelete or ReadOnly?
**A:** ReadOnly.

**Q975.** Scenario: prevent a production database from being accidentally deleted. Which feature?
**A:** A CanNotDelete lock.

**Q976.** Locks or RBAC for stopping an admin from accidentally deleting a resource?
**A:** Locks, because they override even admin permissions until removed.

**Q977.** Does a lock stop a resource group deletion?
**A:** A CanNotDelete lock on the group (or any resource inside) blocks the group delete.

**Q978.** Is a lock a security feature against attackers?
**A:** It is a safeguard against accidents, not a complete security control.

---

## 9.4 Compliance Resources and Privacy

**Q979.** What is the Microsoft Trust Center?
**A:** A site describing Microsoft's security, privacy, and compliance practices.

**Q980.** What is the Service Trust Portal?
**A:** A portal with audit reports, certifications, and compliance guides for Microsoft cloud services.

**Q981.** What is Compliance Manager?
**A:** A tool that assesses your compliance posture and gives recommended actions against regulations.

**Q982.** Name some compliance standards Azure supports.
**A:** ISO 27001, SOC 1/2, HIPAA, GDPR, FedRAMP, and PCI DSS.

**Q983.** What is GDPR?
**A:** The EU's General Data Protection Regulation on personal data privacy.

**Q984.** What is HIPAA?
**A:** A US law protecting health information.

**Q985.** What is data sovereignty?
**A:** Data is subject to the laws of the country where it is stored.

**Q986.** What is the Microsoft Privacy Statement?
**A:** A document explaining how Microsoft collects and uses personal data.

**Q987.** What is the Online Services Terms / Product Terms?
**A:** Contractual terms for use of Microsoft online services.

**Q988.** What does Microsoft use customer data for?
**A:** To provide the contracted service; Microsoft does not use customer data for advertising.

**Q989.** Who owns the data you put in Azure?
**A:** You (the customer) own your data.

**Q990.** What is Azure Blueprints' status?
**A:** It is deprecated and retired; use template specs, deployment stacks, and Azure Policy instead.

**Q991.** What are Azure Government and Azure China for in compliance?
**A:** Isolated clouds for meeting specific government or regional regulatory requirements.

**Q992.** Which tool helps you find out whether Azure meets a particular certification?
**A:** The Service Trust Portal or Trust Center.

---

## 9.5 Governance Tool Comparisons

**Q993.** Which tool controls who can do what?
**A:** Azure RBAC.

**Q994.** Which tool controls what can be created and how?
**A:** Azure Policy.

**Q995.** Which tool prevents deletion or changes?
**A:** Resource locks.

**Q996.** Which tool organizes subscriptions for governance at scale?
**A:** Management groups.

**Q997.** Which tool classifies and governs data across the estate?
**A:** Microsoft Purview.

**Q998.** Which tool recommends best practices across reliability, security, cost, performance, and operational excellence?
**A:** Azure Advisor.

**Q999.** Which tool tags resources for reporting?
**A:** Tags.

**Q1000.** Which tool gives you a security score?
**A:** Microsoft Defender for Cloud.

**Q1001.** Which service gives audit reports about Microsoft's compliance?
**A:** Service Trust Portal.

**Q1002.** A new rule says all storage must use HTTPS. Which tool enforces it?
**A:** Azure Policy.

**Q1003.** A user can delete VMs but should not. Which tool changes this?
**A:** RBAC (reduce the role).

**Q1004.** You want to accidentally-proof a critical resource group from deletion. Which tool?
**A:** CanNotDelete lock.
