# Part 12 — Exam-Style Scenarios and Cross-Topic Review (All Skill Groups)

**Covers:** scenario questions that mix concepts from every skill group. Pick the best Azure service or concept for each situation.

---

## 12.1 Cloud Concepts Scenarios

**Q1178.** A retailer's website traffic triples every November and drops in January. Which cloud benefit addresses this?
**A:** Elasticity (scale out for the peak, scale in afterward and pay only for what you use).

**Q1179.** A company wants to stop buying servers every three years. Which financial shift does the cloud offer?
**A:** Moving from CapEx to OpEx.

**Q1180.** A hospital must keep patient records in its own building but wants to run analytics in Azure. Which model?
**A:** Hybrid cloud.

**Q1181.** A team wants to run code only when a file lands in storage and pay nothing otherwise. Which approach?
**A:** Serverless (Azure Functions with a blob trigger).

**Q1182.** A developer wants to publish a website without managing the OS or web server. Which service type?
**A:** PaaS (Azure App Service).

**Q1183.** An admin must install a custom kernel driver on the server. Which service type is required?
**A:** IaaS.

**Q1184.** After moving email to Microsoft 365, who still must protect user accounts and data?
**A:** The customer.

**Q1185.** A business wants to cut its monthly bill for a VM that runs 24/7 for three years. Which option?
**A:** A 3-year reservation (plus Azure Hybrid Benefit if it has licenses).

**Q1186.** A nightly batch job can be interrupted and restarted. Which VM pricing option is cheapest?
**A:** Spot VMs.

**Q1187.** A startup wants to test an idea for two weeks without upfront cost. Which pricing model?
**A:** Pay-as-you-go.

**Q1188.** A company says "our app must still work if one datacenter in the region burns down". Which feature?
**A:** Availability zones.

**Q1189.** A company says "our app must still work if the whole region is lost". Which approach?
**A:** Deploy across multiple regions (for example a region pair) with global traffic routing.

**Q1190.** A service has a 99.95% SLA and depends on another service with a 99.9% SLA. Is the composite SLA above or below 99.9%?
**A:** Below (the product of the two is lower than either).

---

## 12.2 Architecture and Compute Scenarios

**Q1191.** A government contractor must keep data in a physically isolated Azure environment for US agencies. Which?
**A:** Azure Government.

**Q1192.** A finance team needs one place to enforce policy across 40 subscriptions. Which scope?
**A:** A management group.

**Q1193.** You delete a resource group by mistake. What happens to the VMs inside?
**A:** They are deleted too.

**Q1194.** Two departments need separate invoices. Which Azure construct separates billing?
**A:** Separate subscriptions.

**Q1195.** A web tier needs automatic scale-out of identical VMs. Which service?
**A:** Virtual Machine Scale Sets.

**Q1196.** A fixed set of two different VMs must survive rack failures and planned maintenance in one datacenter. Which feature?
**A:** An availability set.

**Q1197.** Remote contractors need a secure Windows 11 desktop in the cloud. Which service?
**A:** Azure Virtual Desktop.

**Q1198.** A team wants to run a Docker container for a short job without setting up Kubernetes. Which service?
**A:** Azure Container Instances.

**Q1199.** A company runs hundreds of microservices and needs auto-healing and rolling updates. Which service?
**A:** Azure Kubernetes Service.

**Q1200.** A workflow must connect Salesforce, Outlook, and SharePoint with minimal code. Which service?
**A:** Azure Logic Apps.

---

## 12.3 Networking Scenarios

**Q1201.** A branch office needs an encrypted tunnel to Azure over its existing internet connection. Which service?
**A:** Azure VPN Gateway (site-to-site).

**Q1202.** A company needs a private, high-throughput link to Azure that avoids the internet. Which service?
**A:** Azure ExpressRoute.

**Q1203.** A traveling employee needs to reach a VNet from a laptop. Which VPN type?
**A:** Point-to-site VPN.

**Q1204.** Two VNets in different regions must talk privately at low latency without gateways. Which feature?
**A:** Global VNet peering.

**Q1205.** A storage account must be reachable only through a private IP inside your VNet. Which feature?
**A:** A private endpoint (Azure Private Link).

**Q1206.** You must allow only HTTPS from the internet to a web subnet. Which resource?
**A:** A network security group with an allow rule for port 443.

**Q1207.** Users worldwide need the nearest healthy web endpoint plus WAF. Which service?
**A:** Azure Front Door.

**Q1208.** You need to host the DNS records for your company domain in Azure. Which service?
**A:** Azure DNS.

**Q1209.** Admins need RDP to VMs with no public IPs and no exposed ports. Which service?
**A:** Azure Bastion.

---

## 12.4 Storage and Migration Scenarios

**Q1210.** Seven-year compliance backups are almost never read. Which blob tier?
**A:** Archive.

**Q1211.** Product images are viewed thousands of times a day. Which blob tier?
**A:** Hot.

**Q1212.** A workload cannot lose data even if an entire region is destroyed, and you want zone protection in the primary. Which redundancy?
**A:** GZRS (or RA-GZRS if you also need read access to the secondary).

**Q1213.** You want the cheapest redundancy and can accept losing data if a datacenter is destroyed. Which?
**A:** LRS.

**Q1214.** An office file server should keep hot files locally and tier cold ones to Azure. Which service?
**A:** Azure File Sync.

**Q1215.** An admin wants a graphical tool to browse blobs and upload files. Which?
**A:** Azure Storage Explorer.

**Q1216.** A script must bulk copy terabytes from a local disk to a storage account. Which tool?
**A:** AzCopy.

**Q1217.** A company has 300 TB to move and a slow internet link. Which service?
**A:** Azure Data Box.

**Q1218.** A company wants to assess 200 on-premises VMs for readiness and cost before moving. Which service?
**A:** Azure Migrate.

---

## 12.5 Identity and Security Scenarios

**Q1219.** Users should sign in once and open Microsoft 365 and a third-party SaaS app without more prompts. Which concept?
**A:** Single sign-on (SSO).

**Q1220.** Sign-ins from outside the country must be blocked. Which feature?
**A:** Conditional Access.

**Q1221.** A legacy app in Azure needs LDAP and Kerberos with no domain controllers to manage. Which service?
**A:** Microsoft Entra Domain Services.

**Q1222.** A partner company's staff need access to one of your apps using their own work accounts. Which feature?
**A:** Microsoft Entra B2B collaboration.

**Q1223.** A user should restart VMs in one resource group but not delete them or change networking. Which approach?
**A:** Assign a narrowly scoped built-in or custom role at the resource group scope.

**Q1224.** An admin needs elevated rights for two hours only, with approval. Which service?
**A:** Microsoft Entra Privileged Identity Management.

**Q1225.** Which Zero Trust principle says to design as if attackers are already inside?
**A:** Assume breach.

**Q1226.** Which tool shows your overall secure score and gives hardening recommendations?
**A:** Microsoft Defender for Cloud.

**Q1227.** An app needs to read secrets without storing passwords in code. Which two services work together?
**A:** Azure Key Vault and a managed identity.

---

## 12.6 Management, Cost, and Governance Scenarios

**Q1228.** Management wants a cost estimate for a planned deployment. Which tool?
**A:** The Azure pricing calculator.

**Q1229.** Management wants an email when actual spend reaches 80% of the monthly plan. Which feature?
**A:** A budget with an alert in Microsoft Cost Management.

**Q1230.** Finance wants costs grouped by department. Which feature makes this possible?
**A:** Tags (such as Department) plus cost analysis grouped by tag.

**Q1231.** Every new resource must be created only in two approved regions. Which service?
**A:** Azure Policy (allowed locations).

**Q1232.** A production database must not be deleted by accident, even by an Owner. Which feature?
**A:** A CanNotDelete resource lock.

**Q1233.** The company must find where credit card numbers are stored across Azure, on-premises, and SaaS. Which service?
**A:** Microsoft Purview.

**Q1234.** Auditors ask for Microsoft's SOC and ISO audit reports. Where do you get them?
**A:** The Service Trust Portal.

**Q1235.** On-premises and AWS servers must be governed from the Azure portal. Which service?
**A:** Azure Arc.

**Q1236.** A team wants repeatable deployments of identical environments from a file kept in source control. Which approach?
**A:** Infrastructure as code with ARM templates or Bicep.

**Q1237.** Which tool is the engine behind the portal, CLI, and PowerShell, giving consistent results?
**A:** Azure Resource Manager.

**Q1238.** An engineer wants to script Azure tasks on a Mac with commands starting with az. Which tool?
**A:** Azure CLI.

**Q1239.** An engineer is on a locked-down Chromebook and needs a shell for Azure. Which?
**A:** Azure Cloud Shell.

**Q1240.** You want recommendations to shrink underused VMs and enable backups. Which tool?
**A:** Azure Advisor.

**Q1241.** You need to know whether a regional Azure incident is affecting your services. Which tool?
**A:** Azure Service Health.

**Q1242.** You need to know why one specific VM became unavailable. Which tool?
**A:** Resource Health.

**Q1243.** You want an SMS when average CPU stays above 90% for 10 minutes. Which feature?
**A:** An Azure Monitor metric alert with an action group.

**Q1244.** Developers need request traces and exceptions for a live web app. Which service?
**A:** Application Insights.

**Q1245.** You need to query three weeks of logs with KQL. Which tool?
**A:** Log Analytics in Azure Monitor.

---

## 12.7 Quick-Fire Comparisons

**Q1246.** Azure Policy or RBAC: "Who can create VMs?"
**A:** RBAC.

**Q1247.** Azure Policy or RBAC: "VMs may only use approved sizes"?
**A:** Azure Policy.

**Q1248.** Lock or Policy: stop anyone from deleting a resource?
**A:** Lock.

**Q1249.** Pricing calculator or Cost Management: forecast a future deployment?
**A:** Pricing calculator.

**Q1250.** Pricing calculator or Cost Management: review what you actually spent last month?
**A:** Cost Management.

**Q1251.** Entra ID or Entra Domain Services: modern OAuth and SAML sign-in?
**A:** Entra ID.

**Q1252.** VPN Gateway or ExpressRoute: encrypted tunnel over the public internet?
**A:** VPN Gateway.

**Q1253.** Load Balancer or Application Gateway: URL-path-based routing?
**A:** Application Gateway.

**Q1254.** Advisor or Defender for Cloud: cost and performance recommendations?
**A:** Advisor.

**Q1255.** Service Health or Resource Health: scope is Azure services and regions you use?
**A:** Service Health.

**Q1256.** ACI or AKS: simplest way to run one container?
**A:** ACI.

**Q1257.** Availability set or availability zone: protection from a full datacenter failure?
**A:** Availability zone.

**Q1258.** Azure Migrate or Azure Arc: moves workloads into Azure?
**A:** Azure Migrate.

**Q1259.** AzCopy or Storage Explorer: command-line copy utility?
**A:** AzCopy.
