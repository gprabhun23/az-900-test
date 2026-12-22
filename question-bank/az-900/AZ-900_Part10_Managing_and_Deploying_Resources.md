# Part 10 — Managing and Deploying Azure Resources (Skill Group 3, continued)

**Covers:** Azure portal · Cloud Shell · Azure CLI · Azure PowerShell · Azure Arc · infrastructure as code · Azure Resource Manager · ARM templates · Bicep

---

## 10.1 Azure Portal

**Q1005.** What is the Azure portal?
**A:** A web-based graphical interface to create, manage, and monitor Azure resources.

**Q1006.** Is the Azure portal a command-line tool?
**A:** No, it is a GUI.

**Q1007.** What can you customize in the portal?
**A:** Dashboards, favorites, and views.

**Q1008.** What is an Azure dashboard?
**A:** A customizable workspace of tiles showing resources and metrics.

**Q1009.** Is the portal good for repetitive automation?
**A:** No. Use scripts or templates for repeatable tasks.

**Q1010.** Is the Azure portal available 24/7 from any browser?
**A:** Yes.

**Q1011.** What is the Azure mobile app for?
**A:** Monitoring and managing resources from a phone.

**Q1012.** What are blades?
**A:** Panels in the portal that show details of resources (a classic term).

**Q1013.** Which URL is the portal?
**A:** portal.azure.com.

**Q1014.** What is the Azure portal's advantage for beginners?
**A:** Visual guidance and wizards.

**Q1015.** What is a resource blade's "Activity log"?
**A:** A record of operations performed on the resource.

**Q1016.** Does the portal use Azure Resource Manager behind the scenes?
**A:** Yes.

---

## 10.2 Azure Cloud Shell

**Q1017.** What is Azure Cloud Shell?
**A:** A browser-based, authenticated shell for managing Azure with Bash or PowerShell.

**Q1018.** Do you need to install anything to use Cloud Shell?
**A:** No.

**Q1019.** Which shell experiences does Cloud Shell offer?
**A:** Bash and PowerShell.

**Q1020.** What does Cloud Shell require for persistence?
**A:** An Azure Files share to store your files (a storage account).

**Q1021.** Is Cloud Shell pre-authenticated?
**A:** Yes, with your portal login.

**Q1022.** What tools come preinstalled in Cloud Shell?
**A:** Azure CLI, Azure PowerShell, Git, text editors, and more.

**Q1023.** Where can you open Cloud Shell?
**A:** From the portal, shell.azure.com, or the Azure mobile app.

**Q1024.** Does Cloud Shell time out?
**A:** Yes, after a period of inactivity.

**Q1025.** Is the Cloud Shell VM yours to manage?
**A:** No, it is a temporary Microsoft-managed host.

**Q1026.** What is the benefit of Cloud Shell on a Chromebook or tablet?
**A:** You can manage Azure without installing local tools.

---

## 10.3 Azure CLI

**Q1027.** What is the Azure CLI?
**A:** A cross-platform command-line tool for managing Azure resources.

**Q1028.** What command prefix do Azure CLI commands use?
**A:** az.

**Q1029.** On which platforms does Azure CLI run?
**A:** Windows, macOS, and Linux.

**Q1030.** What command logs you in?
**A:** az login.

**Q1031.** What command creates a resource group?
**A:** az group create.

**Q1032.** What command creates a VM?
**A:** az vm create.

**Q1033.** What command lists subscriptions?
**A:** az account list.

**Q1034.** Which shell style do CLI commands follow?
**A:** Bash-style syntax (works in other shells too).

**Q1035.** Can you run Azure CLI in scripts?
**A:** Yes, for automation.

**Q1036.** Is the Azure CLI built on ARM?
**A:** Yes, it calls the Azure Resource Manager REST APIs.

**Q1037.** Where can you use the Azure CLI?
**A:** Local terminals, Cloud Shell, and CI/CD pipelines.

---

## 10.4 Azure PowerShell

**Q1038.** What is Azure PowerShell?
**A:** A set of PowerShell cmdlets (the Az module) for managing Azure resources.

**Q1039.** What naming style do PowerShell cmdlets use?
**A:** Verb-Noun, such as New-AzResourceGroup.

**Q1040.** What cmdlet logs you in?
**A:** Connect-AzAccount.

**Q1041.** What cmdlet creates a VM?
**A:** New-AzVM.

**Q1042.** What cmdlet creates a resource group?
**A:** New-AzResourceGroup.

**Q1043.** Does PowerShell run cross-platform?
**A:** Yes, PowerShell 7 runs on Windows, macOS, and Linux.

**Q1044.** Which module name contains Azure cmdlets?
**A:** Az.

**Q1045.** Azure CLI or Azure PowerShell: which has az commands?
**A:** Azure CLI.

**Q1046.** Azure CLI or Azure PowerShell: which uses cmdlets?
**A:** Azure PowerShell.

**Q1047.** Which is a good choice for Windows admins used to PowerShell scripting?
**A:** Azure PowerShell.

**Q1048.** Can both tools do the same Azure tasks?
**A:** Largely yes; choose based on preference.

---

## 10.5 Azure Arc

**Q1049.** What is Azure Arc?
**A:** A service that extends Azure management and services to resources outside Azure: on-premises, other clouds, and the edge.

**Q1050.** What can Azure Arc manage?
**A:** Servers, Kubernetes clusters, SQL Server, and data services.

**Q1051.** What does Arc do for non-Azure servers?
**A:** Projects them into Azure Resource Manager so you can manage them like Azure resources.

**Q1052.** Can you apply Azure Policy to Arc-enabled servers?
**A:** Yes.

**Q1053.** Can you use tags and RBAC with Arc-enabled resources?
**A:** Yes.

**Q1054.** What is the benefit of Azure Arc?
**A:** A single control plane for hybrid and multicloud governance, monitoring, and security.

**Q1055.** Does Arc move your servers to Azure?
**A:** No. They stay where they are; Arc just manages them from Azure.

**Q1056.** What agent is installed on an Arc-enabled server?
**A:** The Connected Machine agent.

**Q1057.** Which scenario fits Arc?
**A:** Managing on-premises and AWS VMs through the Azure portal.

**Q1058.** Azure Arc or Azure Migrate: extends Azure management to existing servers without moving them?
**A:** Azure Arc.

---

## 10.6 Infrastructure as Code (IaC)

**Q1059.** What is infrastructure as code?
**A:** Managing and provisioning infrastructure with code and templates instead of manual processes.

**Q1060.** What are the benefits of IaC?
**A:** Consistency, repeatability, speed, versioning, and fewer human errors.

**Q1061.** What is declarative IaC?
**A:** You describe the desired end state and the platform figures out how to reach it.

**Q1062.** What is imperative IaC?
**A:** You script the exact steps to run in order.

**Q1063.** Is an ARM template declarative or imperative?
**A:** Declarative.

**Q1064.** Is an Azure CLI script declarative or imperative?
**A:** Imperative.

**Q1065.** What does idempotent mean?
**A:** Running the same deployment multiple times gives the same result without errors or duplicates.

**Q1066.** Name popular IaC tools for Azure.
**A:** ARM templates, Bicep, Terraform, and Ansible.

**Q1067.** Why store IaC files in source control?
**A:** To track changes, review, and roll back.

**Q1068.** How does IaC help avoid configuration drift?
**A:** By redeploying from a known definition.

**Q1069.** What is Bicep?
**A:** A simpler, domain-specific language for deploying Azure resources that compiles to ARM templates.

**Q1070.** Is Bicep a replacement for ARM?
**A:** No. It is a friendlier way to write ARM deployments.

**Q1071.** What is Terraform?
**A:** A third-party multi-cloud IaC tool using HCL.

---

## 10.7 Azure Resource Manager (ARM) and ARM Templates

**Q1072.** What is Azure Resource Manager?
**A:** The deployment and management service for Azure that provides a consistent management layer.

**Q1073.** Which interfaces send requests through ARM?
**A:** Portal, CLI, PowerShell, REST API, and SDKs.

**Q1074.** What is the benefit of this?
**A:** Consistent results and capabilities no matter which tool you use.

**Q1075.** What can ARM do with RBAC, locks, and tags?
**A:** Apply them to resources consistently through the management layer.

**Q1076.** What is an ARM template?
**A:** A JSON file that declares the resources to deploy and their configuration.

**Q1077.** Name main sections of an ARM template.
**A:** Parameters, variables, resources, and outputs.

**Q1078.** What are template parameters?
**A:** Values you supply at deployment to customize it.

**Q1079.** What are template outputs?
**A:** Values returned after deployment, such as a URL.

**Q1080.** Can an ARM template deploy dependent resources in the correct order?
**A:** Yes, with dependency definitions.

**Q1081.** Are ARM templates reusable across environments?
**A:** Yes, using parameters.

**Q1082.** What is a template spec?
**A:** A resource that stores an ARM template for sharing and reuse.

**Q1083.** What format are ARM templates written in?
**A:** JSON.

**Q1084.** What is an Azure resource provider?
**A:** A service that supplies resource types to ARM, such as Microsoft.Compute.

**Q1085.** Do you need to know the exact order to create resources with ARM?
**A:** No. ARM resolves dependencies.

**Q1086.** Can ARM templates be validated before deploying?
**A:** Yes, with what-if and validation.

**Q1087.** What is what-if?
**A:** A preview of what changes a deployment would make.

**Q1088.** Which tool do you use to export a template of an existing resource?
**A:** The portal's Export template feature.

**Q1089.** Manual portal clicks or ARM template for deploying 50 identical environments?
**A:** ARM template (or Bicep).
