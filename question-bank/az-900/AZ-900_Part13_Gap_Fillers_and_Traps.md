# Part 13 — Gap Fillers, Acronyms, and Exam Traps (All Skill Groups)

**Covers:** data and integration services that appear in scenarios · SLAs, support plans, and service lifecycle · acronym drill · true/false traps · extra scenarios

---

## 13.1 Data and Integration Services (Scenario Support)

**Q1260.** Which Azure service is a managed relational database based on SQL Server?
**A:** Azure SQL Database.

**Q1261.** What is an elastic pool in Azure SQL Database?
**A:** A shared set of resources used by several databases, so you do not size each one for its own peak.

**Q1262.** Which database service gives near-full SQL Server compatibility as a managed service for easy migration?
**A:** Azure SQL Managed Instance.

**Q1263.** Running SQL Server on an Azure VM gives you which service type?
**A:** IaaS, so you patch and manage it yourself.

**Q1264.** Which Azure service stores NoSQL data and replicates it across regions with low latency?
**A:** Azure Cosmos DB.

**Q1265.** Which API models does Cosmos DB support?
**A:** NoSQL, MongoDB, Cassandra, Gremlin (graph), and Table, plus PostgreSQL.

**Q1266.** What are the five Cosmos DB consistency levels?
**A:** Strong, bounded staleness, session, consistent prefix, and eventual.

**Q1267.** Which Cosmos DB consistency level is the strongest?
**A:** Strong.

**Q1268.** Which service is an in-memory cache that speeds up apps by keeping hot data in memory?
**A:** Azure Cache for Redis.

**Q1269.** Which service is the managed open-source PostgreSQL option?
**A:** Azure Database for PostgreSQL.

**Q1270.** Which service is the managed open-source MySQL option?
**A:** Azure Database for MySQL.

**Q1271.** Which service is used to build ETL and data pipelines that move and transform data?
**A:** Azure Data Factory.

**Q1272.** Which service combines data warehousing and big-data analytics?
**A:** Azure Synapse Analytics.

**Q1273.** Which service is an Apache Spark-based analytics platform for data engineering and machine learning?
**A:** Azure Databricks.

**Q1274.** Which service ingests millions of events per second from apps and devices?
**A:** Azure Event Hubs.

**Q1275.** Which service connects, monitors, and manages IoT devices?
**A:** Azure IoT Hub.

**Q1276.** Which service is an enterprise message broker with queues and topics?
**A:** Azure Service Bus.

**Q1277.** Which service routes events from sources to handlers, such as a blob upload triggering a function?
**A:** Azure Event Grid.

**Q1278.** Which Azure services provide ready-made vision, speech, language, and decision AI through APIs?
**A:** Azure AI services.

**Q1279.** Which service is used to build, train, and deploy your own machine learning models?
**A:** Azure Machine Learning.

**Q1280.** Which Azure service helps you create bots?
**A:** Azure AI Bot Service.

**Q1281.** Which service holds backup data in a vault for VMs and databases?
**A:** An Azure Recovery Services vault (Azure Backup).

**Q1282.** Which service orchestrates VM failover to a secondary region for disaster recovery?
**A:** Azure Site Recovery.

**Q1283.** Which service automates update installation and patch assessment for VMs?
**A:** Azure Update Manager.

**Q1284.** Which service runs scripted runbooks to automate repetitive operations?
**A:** Azure Automation.

**Q1285.** Which services host code repositories and CI/CD pipelines?
**A:** GitHub and Azure DevOps.

---

## 13.2 SLAs, Support Plans, and Service Lifecycle

**Q1286.** About how much downtime per month does a 99.9% SLA allow?
**A:** About 43 minutes.

**Q1287.** About how much downtime per month does a 99.99% SLA allow?
**A:** About 4 minutes.

**Q1288.** About how much downtime per year does a 99.95% SLA allow?
**A:** About 4.4 hours.

**Q1289.** About how much downtime per year does a 99.999% SLA allow?
**A:** About 5 minutes.

**Q1290.** What is the composite SLA of a service at 99.95% that depends on one at 99.9%?
**A:** About 99.85% (multiply 0.9995 by 0.999).

**Q1291.** How do you work out a composite SLA for serial dependencies?
**A:** Multiply the individual SLA percentages.

**Q1292.** Does adding a redundant copy of a component raise or lower its availability?
**A:** Raise it.

**Q1293.** Which Azure support plan is free?
**A:** Basic.

**Q1294.** What does Basic support cover?
**A:** Billing and subscription questions, documentation, self-help, and Service Health. No technical support cases.

**Q1295.** Which plan is meant for trial and non-production use and gives business-hours technical support by email?
**A:** Developer.

**Q1296.** Which plan is meant for production workloads and adds 24/7 technical support?
**A:** Standard.

**Q1297.** Which plan adds faster response, architecture guidance, and a designated delivery manager for business-critical workloads?
**A:** Professional Direct (and higher Unified-level offerings).

**Q1298.** Do all paid support plans include 24/7 phone support?
**A:** No. Developer is business hours; Standard and above are 24/7.

**Q1299.** Where do you open a support request in Azure?
**A:** In the Azure portal, under Help + support.

**Q1300.** What are the three stages a new Azure service moves through?
**A:** Private preview, public preview, and general availability.

**Q1301.** What is a private preview?
**A:** Early access for invited customers to test and give feedback.

**Q1302.** What is a public preview?
**A:** Open to all customers to try, usually without an SLA and not recommended for production.

**Q1303.** What does general availability (GA) mean?
**A:** The service is released for production use and covered by its SLA.

**Q1304.** Where can you see which features are in preview or newly released?
**A:** Azure updates (azure.microsoft.com/updates).

**Q1305.** Can you enable preview features from the Azure portal?
**A:** Yes, for many services, through the Preview features page for your subscription.

**Q1306.** Does the SLA for a service apply if you deploy only one instance of it?
**A:** It depends on the service. Many VM SLAs require specific setups such as premium disks, availability sets, or zones.

**Q1307.** Where do you find the SLA for each Azure service?
**A:** The Service Level Agreements page for Microsoft online services.

**Q1308.** Who decides which resources you need to meet your own availability target?
**A:** You do. Microsoft provides the SLA, and you design the architecture.

---

## 13.3 Acronym Drill

**Q1309.** What does IaaS stand for?
**A:** Infrastructure as a Service.

**Q1310.** What does RBAC stand for?
**A:** Role-based access control.

**Q1311.** What does ARM stand for in Azure?
**A:** Azure Resource Manager.

**Q1312.** What does NSG stand for?
**A:** Network security group.

**Q1313.** What does VNet stand for?
**A:** Virtual network.

**Q1314.** What does DNS stand for?
**A:** Domain Name System.

**Q1315.** What does SSO stand for?
**A:** Single sign-on.

**Q1316.** What does MFA stand for?
**A:** Multifactor authentication.

**Q1317.** What does SSPR stand for?
**A:** Self-service password reset.

**Q1318.** What does PIM stand for in Entra?
**A:** Privileged Identity Management.

**Q1319.** What does KQL stand for?
**A:** Kusto Query Language.

**Q1320.** What does AKS stand for?
**A:** Azure Kubernetes Service.

**Q1321.** What does ACI stand for?
**A:** Azure Container Instances.

**Q1322.** What does AVD stand for?
**A:** Azure Virtual Desktop.

**Q1323.** What does VMSS stand for?
**A:** Virtual Machine Scale Set.

**Q1324.** What does LRS stand for?
**A:** Locally redundant storage.

**Q1325.** What does ZRS stand for?
**A:** Zone-redundant storage.

**Q1326.** What does GRS stand for?
**A:** Geo-redundant storage.

**Q1327.** What does GZRS stand for?
**A:** Geo-zone-redundant storage.

**Q1328.** What does CSPM stand for?
**A:** Cloud security posture management.

**Q1329.** What does CWPP stand for?
**A:** Cloud workload protection platform.

**Q1330.** What does SIEM stand for?
**A:** Security information and event management.

**Q1331.** What does SOAR stand for?
**A:** Security orchestration, automation, and response.

**Q1332.** What does TCO stand for?
**A:** Total cost of ownership.

**Q1333.** What do CapEx and OpEx stand for?
**A:** Capital expenditure and operational expenditure.

**Q1334.** What does CSP stand for in Azure licensing?
**A:** Cloud Solution Provider.

**Q1335.** What does GA stand for?
**A:** General availability.

**Q1336.** What does SAS stand for in storage?
**A:** Shared access signature.

**Q1337.** What does SMB stand for?
**A:** Server Message Block, the file-sharing protocol used by Azure Files.

**Q1338.** What does NIC stand for?
**A:** Network interface card (network interface).

**Q1339.** What does UDR stand for?
**A:** User-defined route.

**Q1340.** What does WAF stand for?
**A:** Web application firewall.

**Q1341.** What does CDN stand for?
**A:** Content delivery network.

**Q1342.** What does DDoS stand for?
**A:** Distributed denial of service.

**Q1343.** What does RDP stand for?
**A:** Remote Desktop Protocol.

**Q1344.** What does SSH stand for?
**A:** Secure Shell.

**Q1345.** What does IaC stand for?
**A:** Infrastructure as code.

**Q1346.** What do RPO and RTO mean?
**A:** Recovery point objective (how much data you can lose) and recovery time objective (how long you can be down).

**Q1347.** What does SaaS stand for?
**A:** Software as a Service.

**Q1348.** What does PaaS stand for?
**A:** Platform as a Service.

---

## 13.4 True or False Traps

**Q1349.** True or false: Azure Policy decides which users can create resources.
**A:** False. RBAC decides who can act. Policy decides what the resources can look like.

**Q1350.** True or false: A resource group can contain resources from several regions.
**A:** True.

**Q1351.** True or false: A resource can belong to two resource groups at once.
**A:** False.

**Q1352.** True or false: Deleting a management group deletes the subscriptions inside it.
**A:** False. The subscriptions move up to the parent group.

**Q1353.** True or false: Inbound data transfer into Azure is free.
**A:** True.

**Q1354.** True or false: A stopped (not deallocated) VM still incurs compute charges.
**A:** True.

**Q1355.** True or false: Tags are inherited from the resource group automatically.
**A:** False.

**Q1356.** True or false: A budget in Cost Management stops your resources when the limit is reached.
**A:** False. It alerts you and can trigger actions, but does not stop resources by default.

**Q1357.** True or false: Azure Advisor changes your resources automatically.
**A:** False. It only recommends.

**Q1358.** True or false: A ReadOnly lock still lets you delete the resource.
**A:** False.

**Q1359.** True or false: A lock applies to Owners as well.
**A:** True.

**Q1360.** True or false: Azure Arc moves on-premises servers into Azure.
**A:** False. It manages them from Azure where they are.

**Q1361.** True or false: Azure Bastion needs a public IP on each VM you connect to.
**A:** False.

**Q1362.** True or false: VNet peering is transitive.
**A:** False.

**Q1363.** True or false: ExpressRoute traffic goes over the public internet.
**A:** False.

**Q1364.** True or false: A site-to-site VPN sends traffic over the public internet, encrypted.
**A:** True.

**Q1365.** True or false: Archive tier data can be read immediately.
**A:** False. It must be rehydrated first.

**Q1366.** True or false: ZRS protects against a full region outage.
**A:** False.

**Q1367.** True or false: GRS copies data to the paired region.
**A:** True.

**Q1368.** True or false: Conditional Access requires Microsoft Entra ID P1 or higher.
**A:** True.

**Q1369.** True or false: Microsoft Entra ID and on-premises Active Directory are the same product.
**A:** False.

**Q1370.** True or false: In Zero Trust, devices inside the corporate network are trusted by default.
**A:** False.

**Q1371.** True or false: Microsoft is responsible for your data classification in Microsoft 365.
**A:** False. The customer is.

**Q1372.** True or false: In PaaS, the customer patches the operating system.
**A:** False.

**Q1373.** True or false: A hybrid cloud requires an on-premises or private component.
**A:** True.

**Q1374.** True or false: Azure Government is open to any company.
**A:** False.

**Q1375.** True or false: Region pairs are chosen by the customer.
**A:** False.

**Q1376.** True or false: Availability zones protect against a whole-region disaster.
**A:** False.

**Q1377.** True or false: An availability set and an availability zone can be applied to the same VM.
**A:** False.

**Q1378.** True or false: Azure Functions needs you to provision and patch servers.
**A:** False.

**Q1379.** True or false: Containers each include their own full guest operating system.
**A:** False. They share the host kernel.

**Q1380.** True or false: The Azure pricing calculator shows what you actually spent last month.
**A:** False. Cost Management does that.

**Q1381.** True or false: Basic support includes technical support cases.
**A:** False.

**Q1382.** True or false: Preview services normally come with an SLA.
**A:** False.

**Q1383.** True or false: A Log Analytics workspace uses KQL.
**A:** True.

**Q1384.** True or false: Resource Health reports on the health of a single resource.
**A:** True.

**Q1385.** True or false: Azure CLI commands begin with the word az.
**A:** True.

**Q1386.** True or false: An ARM template is written in XML.
**A:** False. It is JSON.

**Q1387.** True or false: Bicep compiles to ARM templates.
**A:** True.

**Q1388.** True or false: Cloud Shell requires installing Azure CLI on your computer.
**A:** False.

**Q1389.** True or false: Microsoft Purview is mainly about controlling user access to Azure VMs.
**A:** False. It is data governance and compliance.

---

## 13.5 Extra Scenarios by Topic

**Q1390.** A company wants to store 10 TB of images that users upload and view on a website. Which storage service?
**A:** Azure Blob Storage.

**Q1391.** A legacy app expects a mapped network drive over SMB. Which Azure storage service?
**A:** Azure Files.

**Q1392.** An app must send work items between two components so they run independently. Which storage-based service?
**A:** Azure Queue Storage (or Service Bus for richer messaging).

**Q1393.** A global shopping app needs a database that responds in milliseconds worldwide. Which service?
**A:** Azure Cosmos DB.

**Q1394.** A team wants a managed SQL database and does not want to patch the engine. Which service?
**A:** Azure SQL Database.

**Q1395.** A company has hundreds of thousands of IoT sensors that must send telemetry. Which service manages the devices?
**A:** Azure IoT Hub.

**Q1396.** A web app is slow because it keeps reading the same data from a database. Which service helps?
**A:** Azure Cache for Redis.

**Q1397.** A team needs to move data between sources and transform it on a schedule. Which service?
**A:** Azure Data Factory.

**Q1398.** A company needs to detect faces and read text in images without building models. Which service family?
**A:** Azure AI services.

**Q1399.** A team wants to build and train its own prediction model. Which service?
**A:** Azure Machine Learning.

**Q1400.** A VM was deleted by mistake last week and you need to restore it. Which service would have protected it?
**A:** Azure Backup.

**Q1401.** A company must keep running in another region if the main region fails. Which service replicates VMs?
**A:** Azure Site Recovery.

**Q1402.** Windows VMs across a subscription must be patched on a schedule. Which service?
**A:** Azure Update Manager.

**Q1403.** An engineer wants to run a repeatable operations script on a timer. Which service?
**A:** Azure Automation.

**Q1404.** A finance lead asks "which department spent the most last month?" Which tool and feature?
**A:** Cost Management cost analysis, grouped by a Department tag.

**Q1405.** A manager wants an email if the monthly bill is forecast to exceed the plan. Which feature?
**A:** A budget alert in Cost Management.

**Q1406.** A team needs a dev/test environment that is cheaper than production. Which pricing offer?
**A:** Azure Dev/Test pricing.

**Q1407.** A company owns Windows Server licenses with Software Assurance. How can it cut VM costs?
**A:** Azure Hybrid Benefit.

**Q1408.** A batch analysis can be paused at any time and must be as cheap as possible. Which VM type?
**A:** Spot VMs.

**Q1409.** A steady workload will run for exactly one year. Which commitment lowers the price?
**A:** A 1-year reservation.

**Q1410.** A company wants to cut costs across many compute services with one flexible commitment. Which option?
**A:** An Azure savings plan for compute.

**Q1411.** Auditors need evidence of Microsoft's ISO certifications. Where do you go?
**A:** The Service Trust Portal.

**Q1412.** A user in the finance team must read resources but never change them. Which built-in role?
**A:** Reader.

**Q1413.** A user may manage all resources but must not assign roles. Which built-in role?
**A:** Contributor.

**Q1414.** An admin must give other people access to resources but not manage the resources themselves. Which role?
**A:** User Access Administrator.

**Q1415.** A company wants to block creation of any VM larger than a set size. Which service?
**A:** Azure Policy.

**Q1416.** A critical storage account must not be modified at all during an audit. Which lock?
**A:** ReadOnly.

**Q1417.** Workers sign in once in the morning and reach Teams, Outlook, and a SaaS CRM. Which concept?
**A:** Single sign-on.

**Q1418.** A bank wants users to approve sign-ins on their phone in addition to a password. Which concept?
**A:** Multifactor authentication.

**Q1419.** A company wants employees to sign in with a fingerprint, no password. Which concept?
**A:** Passwordless authentication (for example Windows Hello for Business).

**Q1420.** A retailer wants customers to sign up to its app using Google or Facebook accounts. Which feature?
**A:** Microsoft Entra External ID for customers.

**Q1421.** An admin wants a security score and a list of fixes for open ports. Which tool?
**A:** Microsoft Defender for Cloud.

**Q1422.** A SOC team wants to collect alerts and hunt threats across the company. Which service?
**A:** Microsoft Sentinel.

**Q1423.** A site must survive a DDoS attack on its public IP. Which service?
**A:** Azure DDoS Protection.

**Q1424.** All outbound traffic from a VNet must pass through a central filter with threat intelligence. Which service?
**A:** Azure Firewall.

**Q1425.** A company wants to restrict inbound ports on a single subnet. Which simple tool?
**A:** A network security group.

**Q1426.** A private link to a SQL Database must keep traffic off the public internet. Which feature?
**A:** A private endpoint.

**Q1427.** Two on-premises sites and many VNets must connect through one global hub. Which service?
**A:** Azure Virtual WAN.

**Q1428.** Users should reach the closest of several regional web apps, using DNS only. Which service?
**A:** Azure Traffic Manager.

**Q1429.** A web app needs TLS termination, cookie affinity, and WAF in one region. Which service?
**A:** Azure Application Gateway.

**Q1430.** A team needs fast outbound internet for many VMs through fixed public IPs. Which service?
**A:** Azure NAT Gateway.

**Q1431.** A company wants one web page showing the health of many resources and key charts. Which portal feature?
**A:** An Azure dashboard.

**Q1432.** A developer wants to deploy the same infrastructure on every release and keep it in Git. Which approach?
**A:** Infrastructure as code (Bicep or ARM templates).

**Q1433.** An admin wants to see what an ARM deployment will change before running it. Which feature?
**A:** What-if.

**Q1434.** A team wants to be told when Microsoft schedules maintenance on their region. Which service?
**A:** Azure Service Health alerts.

**Q1435.** An operations team wants a chart of memory usage over the last 30 days. Which service?
**A:** Azure Monitor metrics.

**Q1436.** A developer wants to see which web request caused the exception. Which tool?
**A:** Application Insights.

**Q1437.** An architect wants Azure to suggest ways to improve reliability, security, and cost. Which tool?
**A:** Azure Advisor.

**Q1438.** A company's Linux servers are in AWS and on-premises. They want Azure Policy on them. Which service?
**A:** Azure Arc.

**Q1439.** A large university wants to move 80 TB to Azure but has a slow link. Which service?
**A:** Azure Data Box.

**Q1440.** A team wants to continuously sync an on-premises Windows file server with Azure Files. Which service?
**A:** Azure File Sync.
