# Part 11 — Monitoring Tools in Azure (Skill Group 3, continued)

**Covers:** Azure Advisor · Azure Service Health · Azure Monitor · Log Analytics · Azure Monitor alerts · Application Insights

---

## 11.1 Azure Advisor

**Q1090.** What is Azure Advisor?
**A:** A free, personalized cloud consultant that gives recommendations to optimize your Azure resources.

**Q1091.** What are the five Advisor recommendation categories?
**A:** Reliability, security, performance, cost, and operational excellence.

**Q1092.** What does Advisor analyze?
**A:** Your resource configuration and usage telemetry.

**Q1093.** Does Advisor cost extra?
**A:** No, it is free.

**Q1094.** Give a cost recommendation example.
**A:** Shut down or resize underused VMs.

**Q1095.** Give a reliability recommendation example.
**A:** Add a second VM to an availability set, or enable backup.

**Q1096.** Give a security recommendation example.
**A:** Enable MFA, or close open management ports.

**Q1097.** Give a performance recommendation example.
**A:** Increase database tier or use caching.

**Q1098.** Give an operational excellence recommendation example.
**A:** Use tags or policy, or set up service health alerts.

**Q1099.** What is the Advisor score?
**A:** A measure of how well your resources follow best practices.

**Q1100.** Can Advisor take action automatically?
**A:** It recommends; you decide whether to apply the changes.

**Q1101.** Can you postpone or dismiss recommendations?
**A:** Yes.

**Q1102.** Which service tells you "your VM is underused, consider downsizing"?
**A:** Azure Advisor.

**Q1103.** Can you configure Advisor alerts?
**A:** Yes, to be notified about new recommendations.

**Q1104.** What scope can Advisor be viewed at?
**A:** Subscription or resource group levels.

---

## 11.2 Azure Service Health

**Q1105.** What is Azure Service Health?
**A:** A personalized view of the health of the Azure services and regions you use.

**Q1106.** What are the three parts of Azure Service Health?
**A:** Azure status, Service Health, and Resource Health.

**Q1107.** What does Azure status show?
**A:** A global view of the health of all Azure services and regions.

**Q1108.** What does the Service Health component show?
**A:** Service issues, planned maintenance, and health advisories affecting your subscriptions and regions.

**Q1109.** What does Resource Health show?
**A:** The health of an individual resource, such as one VM.

**Q1110.** Which tool tells you that your VM specifically is unavailable and why?
**A:** Resource Health.

**Q1111.** Which tool tells you about a regional outage affecting your services?
**A:** Service Health.

**Q1112.** Which tool announces upcoming planned maintenance?
**A:** Service Health.

**Q1113.** What are health advisories?
**A:** Notices about changes that may require action, such as feature deprecations.

**Q1114.** Can you create alerts for Service Health events?
**A:** Yes.

**Q1115.** Where can you find the public Azure status page?
**A:** azure.status.microsoft.

**Q1116.** Is Service Health personalized?
**A:** Yes, it filters to your subscriptions, services, and regions.

**Q1117.** What is a post-incident review (PIR)?
**A:** A report explaining a service incident's cause and prevention steps.

**Q1118.** Advisor or Service Health: shows Azure platform incidents?
**A:** Service Health.

**Q1119.** Advisor or Service Health: gives best-practice recommendations?
**A:** Advisor.

---

## 11.3 Azure Monitor

**Q1120.** What is Azure Monitor?
**A:** A platform to collect, analyze, and act on telemetry from your cloud and on-premises environments.

**Q1121.** What two main data types does Azure Monitor collect?
**A:** Metrics and logs.

**Q1122.** What are metrics?
**A:** Numeric values collected at regular intervals, like CPU percentage.

**Q1123.** What are logs?
**A:** Detailed records of events, stored and queried in a workspace.

**Q1124.** What is the Activity log?
**A:** A subscription-level record of control plane operations, such as who created or deleted a resource.

**Q1125.** What are diagnostic settings?
**A:** Settings that route a resource's logs and metrics to destinations such as Log Analytics, storage, or Event Hubs.

**Q1126.** What sources can Azure Monitor collect from?
**A:** Applications, OS, Azure resources, subscriptions, tenants, and custom sources.

**Q1127.** What can you do with Azure Monitor data?
**A:** Visualize, analyze, alert, and autoscale.

**Q1128.** Which tool visualizes monitor data in charts and dashboards?
**A:** Azure Monitor metrics explorer, workbooks, and dashboards.

**Q1129.** What are workbooks?
**A:** Interactive reports that combine text, queries, and charts.

**Q1130.** Does Azure Monitor support autoscale?
**A:** Yes, autoscale rules are part of Azure Monitor.

**Q1131.** What is VM insights?
**A:** Monitoring of VM performance and dependencies using Azure Monitor.

**Q1132.** What is Container insights?
**A:** Monitoring of AKS and container workloads.

**Q1133.** Is Azure Monitor limited to Azure resources?
**A:** No. It can monitor on-premises and other clouds as well.

**Q1134.** Which service would you use to see CPU history of a VM over the last week?
**A:** Azure Monitor metrics.

---

## 11.4 Log Analytics

**Q1135.** What is Log Analytics?
**A:** An Azure Monitor tool for writing queries and analyzing log data in a workspace.

**Q1136.** What is a Log Analytics workspace?
**A:** A storage and query location for log data.

**Q1137.** Which language does Log Analytics use?
**A:** Kusto Query Language (KQL).

**Q1138.** What is KQL used for?
**A:** Searching, filtering, and summarizing log data.

**Q1139.** Can Log Analytics combine data from multiple sources?
**A:** Yes.

**Q1140.** Can you build alerts from Log Analytics queries?
**A:** Yes (log search alerts).

**Q1141.** Where can you run Log Analytics queries?
**A:** In the Azure portal under Logs.

**Q1142.** Which service stores logs used by Microsoft Sentinel?
**A:** A Log Analytics workspace.

**Q1143.** Does Log Analytics keep logs forever?
**A:** No. Retention is configurable and affects cost.

**Q1144.** Which tool do you use to query failed sign-ins across resources?
**A:** Log Analytics.

---

## 11.5 Azure Monitor Alerts

**Q1145.** What are Azure Monitor alerts?
**A:** Automated notifications or actions triggered when conditions in your data are met.

**Q1146.** What are the main alert types?
**A:** Metric alerts, log search alerts, and activity log alerts.

**Q1147.** What is an alert rule?
**A:** A definition of the signal, condition, and action to take.

**Q1148.** What is an action group?
**A:** A collection of notification and action preferences, such as email, SMS, voice, webhook, Logic App, or Function.

**Q1149.** Can an alert trigger an automated response?
**A:** Yes, through an action group (for example a runbook or Logic App).

**Q1150.** What is alert severity?
**A:** A level from 0 (critical) to 4 (verbose) indicating importance.

**Q1151.** Scenario: email the team when CPU stays above 80%. Which feature?
**A:** A metric alert with an action group.

**Q1152.** Scenario: notify when someone deletes a VM. Which alert type?
**A:** Activity log alert.

**Q1153.** Scenario: alert when errors appear in application logs. Which alert type?
**A:** Log search alert.

**Q1154.** Can a single action group be reused by multiple alert rules?
**A:** Yes.

**Q1155.** What are smart groups?
**A:** Automatically grouped related alerts to reduce noise.

---

## 11.6 Application Insights

**Q1156.** What is Application Insights?
**A:** An Azure Monitor feature that provides application performance management (APM) for live web apps.

**Q1157.** What does Application Insights monitor?
**A:** Requests, response times, failure rates, dependencies, exceptions, and page views.

**Q1158.** Which service detects performance anomalies in a web app automatically?
**A:** Application Insights.

**Q1159.** What are availability tests?
**A:** Probes that check from multiple locations whether your app is up and responding.

**Q1160.** Which languages and platforms does Application Insights support?
**A:** .NET, Java, Node.js, Python, JavaScript, and more.

**Q1161.** Does Application Insights work with apps hosted outside Azure?
**A:** Yes.

**Q1162.** Where does Application Insights store its data?
**A:** In a Log Analytics workspace.

**Q1163.** What is distributed tracing?
**A:** Following a request across multiple services to find slow or failing parts.

**Q1164.** What is the application map?
**A:** A visual map of your app components and dependencies with health indicators.

**Q1165.** Which tool helps diagnose why a web app is slow?
**A:** Application Insights.

**Q1166.** Which service tells you if users are hitting exceptions in your code?
**A:** Application Insights.

---

## 11.7 Choosing the Right Monitoring Tool

**Q1167.** Which tool recommends cost and security improvements?
**A:** Azure Advisor.

**Q1168.** Which tool announces Azure outages affecting you?
**A:** Azure Service Health.

**Q1169.** Which tool collects metrics and logs across resources?
**A:** Azure Monitor.

**Q1170.** Which tool runs KQL queries on logs?
**A:** Log Analytics.

**Q1171.** Which tool sends notifications when thresholds are crossed?
**A:** Azure Monitor alerts.

**Q1172.** Which tool monitors the performance of a web application's code?
**A:** Application Insights.

**Q1173.** Which tool shows who modified a resource?
**A:** The Activity log.

**Q1174.** Which tool shows the health of a single VM?
**A:** Resource Health.

**Q1175.** Which tool provides security posture and threat alerts?
**A:** Microsoft Defender for Cloud.

**Q1176.** Monitor, Advisor, or Service Health: tells you CPU usage of a VM?
**A:** Azure Monitor.

**Q1177.** Monitor, Advisor, or Service Health: planned maintenance notice?
**A:** Service Health.
