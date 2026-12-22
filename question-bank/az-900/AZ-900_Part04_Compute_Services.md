# Part 04 — Azure Compute Services (Skill Group 2, continued)

**Covers:** compute types (VMs, containers, functions) · VM options (VMs, Scale Sets, availability sets, Azure Virtual Desktop) · VM resources · application hosting (web apps, containers, VMs)

---

## 4.1 Comparing Compute Types

**Q346.** What are the three main compute types in Azure?
**A:** Virtual machines, containers, and functions (serverless).

**Q347.** Which compute type gives full control of the OS?
**A:** Virtual machines.

**Q348.** Which compute type is event-driven and billed per execution?
**A:** Azure Functions.

**Q349.** Which compute type packages an app with its dependencies and shares the host OS kernel?
**A:** Containers.

**Q350.** Which has the fastest startup: VM or container?
**A:** Container.

**Q351.** Which has the strongest isolation: VM or container?
**A:** VM (each has its own OS).

**Q352.** Which compute type is best for lift-and-shift of legacy apps?
**A:** Virtual machines.

**Q353.** Which compute type is best for microservices?
**A:** Containers.

**Q354.** Which compute type is best for short, event-triggered tasks?
**A:** Functions.

**Q355.** Which compute type needs the most management effort?
**A:** Virtual machines.

**Q356.** Which compute type needs the least management effort?
**A:** Functions.

**Q357.** Which compute type is the most portable between environments?
**A:** Containers.

**Q358.** Is Azure Batch a compute service?
**A:** Yes. It runs large-scale parallel and high-performance computing jobs.

**Q359.** What is Azure Service Fabric?
**A:** A distributed systems platform for building and managing microservices and containers.

**Q360.** What is Azure Dedicated Host?
**A:** Physical servers dedicated to your organization to host your VMs, for compliance or licensing needs.

---

## 4.2 Azure Virtual Machines

**Q361.** What is an Azure virtual machine?
**A:** An on-demand, scalable computing resource that behaves like a physical computer, running in Azure.

**Q362.** Which cloud service type is a VM?
**A:** IaaS.

**Q363.** When should you choose a VM?
**A:** When you need full control over the OS, custom software, or are migrating existing workloads.

**Q364.** What do you manage on an Azure VM?
**A:** The guest OS, patches, installed software, and data.

**Q365.** What does Microsoft manage for an Azure VM?
**A:** The physical host, datacenter, and network infrastructure.

**Q366.** Which operating systems can run on Azure VMs?
**A:** Windows and many Linux distributions.

**Q367.** What is a VM image?
**A:** A template (OS plus optional software) used to create a VM.

**Q368.** Where can you find prebuilt VM images?
**A:** Azure Marketplace.

**Q369.** What is a VM size?
**A:** A combination of CPU, memory, storage, and networking capacity that defines performance and price.

**Q370.** Which VM size family is for general balanced workloads?
**A:** General purpose (B, D series).

**Q371.** Which VM family is for CPU-heavy tasks?
**A:** Compute optimized (F series).

**Q372.** Which VM family is for in-memory databases and large caches?
**A:** Memory optimized (E series).

**Q373.** Which VM family is for high disk throughput and big data?
**A:** Storage optimized (L series).

**Q374.** Which VM family is for AI, graphics, and rendering?
**A:** GPU (N series).

**Q375.** Which VM family is for scientific simulations?
**A:** High performance compute (H series).

**Q376.** Which VM sizes offer burstable CPU for low-use workloads?
**A:** B-series.

**Q377.** Can you resize a VM after creation?
**A:** Yes (it may require a restart).

**Q378.** What is the difference between stopping and deallocating a VM?
**A:** Stopping from inside the OS still bills compute. Deallocating (stop in Azure) releases compute and stops compute charges.

**Q379.** Do you pay for disks of a deallocated VM?
**A:** Yes, storage charges continue.

**Q380.** What is a Spot VM?
**A:** A deeply discounted VM using spare capacity that can be evicted.

**Q381.** What is a reserved VM instance?
**A:** A 1- or 3-year commitment for a discounted rate on VMs.

**Q382.** Does Azure automatically patch your Windows VM's guest OS?
**A:** Not by default for IaaS; you configure update management or auto patching.

**Q383.** What can you use to run scripts at VM startup?
**A:** Custom script extension (VM extensions).

**Q384.** What is a VM extension?
**A:** A small add-on that does post-deployment configuration or automation.

**Q385.** What is a managed identity for a VM?
**A:** An automatically managed identity that lets the VM authenticate to Azure services without storing credentials.

---

## 4.3 Resources Required for a Virtual Machine

**Q386.** Which three categories of resources does a VM need?
**A:** Compute, storage, and networking.

**Q387.** What compute resources does a VM use?
**A:** CPU cores and memory (determined by VM size).

**Q388.** What storage does a VM need?
**A:** At least an OS disk, and optionally data disks and a temporary disk.

**Q389.** What is the temporary disk used for?
**A:** Short-term data like page or swap files; its contents can be lost on maintenance or redeploy.

**Q390.** What is an Azure managed disk?
**A:** A disk whose storage Azure manages for you.

**Q391.** Name common managed disk types.
**A:** Standard HDD, Standard SSD, Premium SSD, and Ultra Disk.

**Q392.** Which disk type has the highest performance?
**A:** Ultra Disk.

**Q393.** What networking resources does a VM need?
**A:** A virtual network, subnet, and network interface (NIC).

**Q394.** What does a NIC do?
**A:** Connects the VM to a virtual network.

**Q395.** What is a public IP address used for with a VM?
**A:** Letting the VM be reached from (or reach out to) the internet.

**Q396.** Is a public IP required for a VM?
**A:** No. You can use only private IPs.

**Q397.** Which resource filters inbound and outbound traffic to a VM's subnet or NIC?
**A:** A network security group (NSG).

**Q398.** Where does a VM get its private IP from?
**A:** The subnet's address range in the virtual network.

**Q399.** What are the minimum required items to create a VM?
**A:** Subscription, resource group, name, region, image, size, admin account, and a network.

**Q400.** What is a VM's OS disk?
**A:** The disk that holds the operating system.

**Q401.** What is a data disk?
**A:** An additional disk for application data.

**Q402.** What is Azure Bastion?
**A:** A managed service for secure RDP/SSH to VMs from the portal, without exposing public IPs.

**Q403.** Why use Bastion instead of a public IP with RDP?
**A:** It reduces exposure to internet attacks.

---

## 4.4 Availability Sets and Scale Sets

**Q404.** What is an availability set?
**A:** A logical grouping of VMs that spreads them across fault domains and update domains inside a datacenter.

**Q405.** What is a fault domain?
**A:** A group of hardware sharing the same power source and network switch (like a rack).

**Q406.** What is an update domain?
**A:** A group of VMs and hardware that can be rebooted together during planned maintenance.

**Q407.** What does an availability set protect against?
**A:** Hardware failures and planned maintenance within a datacenter.

**Q408.** What SLA does an availability set provide?
**A:** 99.95%.

**Q409.** Do availability sets protect against a datacenter outage?
**A:** No. Use availability zones for that.

**Q410.** How many VMs should you place in an availability set for redundancy?
**A:** At least two.

**Q411.** What is a Virtual Machine Scale Set?
**A:** A group of identical, load-balanced VMs that can autoscale.

**Q412.** Why use scale sets?
**A:** To automatically add or remove VM instances based on demand or a schedule.

**Q413.** Do scale sets help with high availability?
**A:** Yes, instances can span zones and fault domains.

**Q414.** What triggers autoscale in a scale set?
**A:** Metrics like CPU usage, or a schedule.

**Q415.** Are VMs in a scale set identical?
**A:** Yes, created from the same image and configuration.

**Q416.** Which distributes traffic across scale set instances?
**A:** A load balancer or application gateway.

**Q417.** Scale set or availability set for automatic scale-out?
**A:** Scale set.

**Q418.** Availability set or scale set for grouping a hand-built set of different VMs for redundancy?
**A:** Availability set.

**Q419.** Can you use availability sets and zones together on the same VM?
**A:** No. A VM uses one or the other.

**Q420.** Which option gives the highest VM SLA?
**A:** Availability zones (99.99%).

---

## 4.5 Azure Virtual Desktop

**Q421.** What is Azure Virtual Desktop?
**A:** A cloud service that delivers virtual Windows desktops and apps to users on any device.

**Q422.** Which cloud model type is Azure Virtual Desktop?
**A:** Desktop-as-a-service, built on Azure infrastructure.

**Q423.** Name a benefit of Azure Virtual Desktop.
**A:** Remote work with central management, strong security, and no data stored on local devices.

**Q424.** What unique OS feature does Azure Virtual Desktop support?
**A:** Multi-session Windows 10/11, with multiple users on one VM.

**Q425.** Which devices can connect to Azure Virtual Desktop?
**A:** Windows, macOS, iOS, Android, and web browsers.

**Q426.** What does Microsoft manage in Azure Virtual Desktop?
**A:** The control plane (gateway, broker, web access).

**Q427.** What does the customer manage in Azure Virtual Desktop?
**A:** Session host VMs, images, and user access.

**Q428.** What protocol is used to deliver the desktop?
**A:** Remote Desktop Protocol (RDP).

**Q429.** When is Azure Virtual Desktop a good choice?
**A:** Remote workforce, contractors, secure access to apps, and bring-your-own-device scenarios.

**Q430.** Can Azure Virtual Desktop deliver individual apps instead of full desktops?
**A:** Yes (RemoteApp).

**Q431.** Which identity service does Azure Virtual Desktop use for sign-in?
**A:** Microsoft Entra ID.

---

## 4.6 Containers

**Q432.** What is a container?
**A:** A lightweight, portable package of an app and its dependencies that runs in isolation.

**Q433.** How do containers differ from VMs?
**A:** Containers share the host OS kernel and are lighter and faster. VMs each include a full guest OS.

**Q434.** What is a container image?
**A:** A read-only template used to create containers.

**Q435.** What is a container registry?
**A:** A repository for storing container images.

**Q436.** Which Azure service is a private container registry?
**A:** Azure Container Registry.

**Q437.** What is Azure Container Instances (ACI)?
**A:** A serverless way to run containers quickly without managing VMs or an orchestrator.

**Q438.** When is ACI a good choice?
**A:** Simple apps, quick tasks, burst workloads, and dev/test.

**Q439.** What is container orchestration?
**A:** Automating deployment, scaling, networking, and healing of many containers.

**Q440.** Which Azure service orchestrates containers with Kubernetes?
**A:** Azure Kubernetes Service (AKS).

**Q441.** What is AKS?
**A:** A managed Kubernetes service where Azure manages the control plane.

**Q442.** What does Azure charge for in AKS?
**A:** The worker node VMs (the control plane is free in the standard free tier).

**Q443.** What is Docker?
**A:** A platform and format for building and running containers.

**Q444.** What is Azure Container Apps?
**A:** A serverless platform for microservices and containers, built on Kubernetes but without managing it.

**Q445.** Which is simpler to use: ACI or AKS?
**A:** ACI.

**Q446.** Which is better for large-scale, complex microservices: ACI or AKS?
**A:** AKS.

**Q447.** Why are containers good for DevOps?
**A:** The same image runs consistently in dev, test, and production.

---

## 4.7 Azure Functions and Logic Apps

**Q448.** What is Azure Functions?
**A:** A serverless compute service that runs code in response to events.

**Q449.** What programming languages does Azure Functions support?
**A:** C#, JavaScript, Python, Java, PowerShell, and more.

**Q450.** What is a function trigger?
**A:** The event that starts a function (HTTP, timer, queue, blob, and so on).

**Q451.** What is a binding?
**A:** A declarative way to connect a function to other resources as input or output.

**Q452.** How does the Consumption plan bill?
**A:** By executions and resource usage, with a free grant.

**Q453.** What is the downside of cold starts?
**A:** The first request after idle time can be slower.

**Q454.** What is Azure Logic Apps for?
**A:** Building automated workflows with little or no code using connectors.

**Q455.** Functions or Logic Apps: designer-based workflows with connectors?
**A:** Logic Apps.

**Q456.** Functions or Logic Apps: custom code responding to events?
**A:** Functions.

---

## 4.8 Application Hosting: App Service

**Q457.** What is Azure App Service?
**A:** A PaaS offering for hosting web apps, REST APIs, and mobile backends.

**Q458.** Which languages does App Service support?
**A:** .NET, Java, Node.js, Python, PHP, and containers.

**Q459.** What is an App Service plan?
**A:** The set of compute resources (region, size, instances) that hosts one or more apps.

**Q460.** Name features of App Service.
**A:** Autoscale, deployment slots, custom domains, SSL/TLS, and CI/CD integration.

**Q461.** What are deployment slots?
**A:** Live staging environments that let you test and swap with production with no downtime.

**Q462.** Who manages the OS and runtime in App Service?
**A:** Microsoft.

**Q463.** Can App Service run on Linux and Windows?
**A:** Yes.

**Q464.** What does App Service charge for?
**A:** The App Service plan compute, not per app.

**Q465.** Which hosting option needs the least maintenance for a web app: VM, container, or App Service?
**A:** App Service.

**Q466.** Which hosting option offers the most control: VM, container, or App Service?
**A:** VM.

**Q467.** A company wants to host a .NET website without managing servers. Best option?
**A:** Azure App Service.

**Q468.** A legacy app needs a custom Windows service installed. Best option?
**A:** A virtual machine.

**Q469.** An app is already packaged in Docker. Best low-management options?
**A:** Azure Container Instances, Container Apps, or App Service for Containers.

**Q470.** What is Azure Static Web Apps?
**A:** A service for hosting static front-ends (React, Angular, and so on) with serverless APIs.

**Q471.** Can App Service scale automatically?
**A:** Yes, with autoscale rules.
