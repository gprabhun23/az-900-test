# Part 05 — Azure Networking Services (Skill Group 2, continued)

**Covers:** virtual networks · subnets · peering · Azure DNS · VPN Gateway · ExpressRoute · public and private endpoints · related traffic and security services

---

## 5.1 Azure Virtual Network (VNet)

**Q472.** What is an Azure virtual network?
**A:** A private, isolated network in Azure that lets resources communicate securely with each other, the internet, and on-premises networks.

**Q473.** What is the main purpose of a VNet?
**A:** To provide isolation and secure communication between Azure resources.

**Q474.** What IP addressing does a VNet use?
**A:** A private address space in CIDR notation, for example 10.0.0.0/16.

**Q475.** What are the private IP ranges (RFC 1918)?
**A:** 10.0.0.0/8, 172.16.0.0/12, and 192.168.0.0/16.

**Q476.** Is a VNet regional or global?
**A:** Regional; it exists in one region and one subscription.

**Q477.** Can a VNet span multiple regions?
**A:** No.

**Q478.** Can resources in the same VNet talk to each other by default?
**A:** Yes.

**Q479.** Can Azure resources in a VNet reach the internet by default?
**A:** Yes, outbound access is allowed by default.

**Q480.** Can the internet reach resources in a VNet by default?
**A:** No, not unless you assign a public IP and allow the traffic.

**Q481.** Is a VNet free?
**A:** Yes; you pay for certain connected components like VPN gateways, peering data, and public IPs.

**Q482.** What can you connect to a VNet?
**A:** VMs, App Service (via integration), AKS, and other services.

**Q483.** What are the three ways a VNet communicates?
**A:** With the internet, with other Azure resources, and with on-premises networks.

**Q484.** How do you connect two VNets?
**A:** VNet peering, or VNet-to-VNet VPN gateway connections.

**Q485.** What is address space overlap and why is it a problem?
**A:** Two networks using the same IP ranges cannot be peered or connected without conflicts.

**Q486.** What is a private IP address?
**A:** An address used inside the VNet that is not reachable from the internet.

**Q487.** What is a public IP address resource?
**A:** An Azure resource providing an internet-routable address.

**Q488.** What is the difference between dynamic and static IP assignment?
**A:** Dynamic can change; static stays the same.

---

## 5.2 Subnets

**Q489.** What is a subnet?
**A:** A range of IP addresses inside a VNet used to segment the network.

**Q490.** Why use subnets?
**A:** To organize resources, improve security, and control traffic between tiers (web, app, database).

**Q491.** Can you apply NSGs to subnets?
**A:** Yes.

**Q492.** Must subnet ranges overlap the VNet address space?
**A:** They must fall inside it but must not overlap each other.

**Q493.** Are some IP addresses reserved in every subnet?
**A:** Yes, Azure reserves five addresses in each subnet.

**Q494.** What is a gateway subnet?
**A:** A dedicated subnet named GatewaySubnet used by VPN and ExpressRoute gateways.

**Q495.** What is AzureBastionSubnet?
**A:** A dedicated subnet required for Azure Bastion.

**Q496.** Typical tiered design uses which subnets?
**A:** Web subnet, application subnet, and database subnet.

**Q497.** Does traffic between subnets in the same VNet require a router?
**A:** No, Azure routes it by default.

**Q498.** What is a user-defined route (UDR)?
**A:** A custom route that overrides default Azure routing, for example to send traffic through a firewall.

---

## 5.3 Network Security Groups and Security

**Q499.** What is a network security group (NSG)?
**A:** A set of allow/deny rules that filter inbound and outbound traffic to Azure resources.

**Q500.** What do NSG rules use to match traffic?
**A:** Source, source port, destination, destination port, and protocol.

**Q501.** How are NSG rules processed?
**A:** By priority, lowest number first.

**Q502.** To which resources can you attach an NSG?
**A:** Subnets and network interfaces.

**Q503.** Is an NSG stateful?
**A:** Yes. Return traffic for an allowed flow is automatically allowed.

**Q504.** What is the default NSG inbound behavior for internet traffic?
**A:** Denied, unless explicitly allowed.

**Q505.** What is Azure Firewall?
**A:** A managed, stateful network firewall service with high availability and scaling.

**Q506.** NSG or Azure Firewall: simple allow/deny filtering at subnet level?
**A:** NSG.

**Q507.** NSG or Azure Firewall: centralized, application-aware filtering and threat intelligence?
**A:** Azure Firewall.

**Q508.** What does Azure DDoS Protection do?
**A:** Defends public IP resources against distributed denial-of-service attacks.

**Q509.** What is a Web Application Firewall (WAF)?
**A:** A firewall that protects web apps from common attacks such as SQL injection and cross-site scripting.

**Q510.** Which services offer WAF?
**A:** Azure Application Gateway and Azure Front Door.

**Q511.** What is a service tag?
**A:** A named group of IP address prefixes for an Azure service, used in NSG rules.

**Q512.** What is an application security group?
**A:** A way to group VMs logically so you can write NSG rules by group instead of by IP.

**Q513.** What is Azure Bastion for?
**A:** Secure RDP/SSH to VMs through the portal without exposing public IPs.

---

## 5.4 VNet Peering

**Q514.** What is VNet peering?
**A:** A direct, private connection between two VNets over the Microsoft backbone network.

**Q515.** What is global VNet peering?
**A:** Peering across different Azure regions.

**Q516.** Does peering traffic travel over the public internet?
**A:** No, it uses the Microsoft backbone.

**Q517.** What is a benefit of VNet peering?
**A:** Low latency, high bandwidth, and private connectivity.

**Q518.** Can VNets in different subscriptions be peered?
**A:** Yes.

**Q519.** Is VNet peering transitive?
**A:** No. If A peers with B and B peers with C, A cannot reach C unless peered or routed through an appliance.

**Q520.** Can peered VNets have overlapping address spaces?
**A:** No.

**Q521.** Does peering require a gateway?
**A:** No.

**Q522.** What is a hub-and-spoke topology?
**A:** A central hub VNet shares services, and spoke VNets peer to it.

**Q523.** What is Azure Virtual WAN?
**A:** A networking service that unifies branch, VPN, ExpressRoute, and VNet connectivity in a global hub design.

---

## 5.5 Azure VPN Gateway

**Q524.** What is an Azure VPN Gateway?
**A:** A gateway that sends encrypted traffic between an Azure VNet and another network over the public internet.

**Q525.** What does VPN stand for?
**A:** Virtual Private Network.

**Q526.** What is a site-to-site VPN?
**A:** An encrypted connection between your on-premises network and an Azure VNet.

**Q527.** What is a point-to-site VPN?
**A:** An encrypted connection from an individual client device to an Azure VNet.

**Q528.** What is a VNet-to-VNet VPN?
**A:** An encrypted connection between two Azure VNets using VPN gateways.

**Q529.** Which VPN type suits a remote worker's laptop?
**A:** Point-to-site.

**Q530.** Which VPN type suits connecting a branch office?
**A:** Site-to-site.

**Q531.** What protocols secure VPN traffic?
**A:** IPsec/IKE (and SSTP, OpenVPN for point-to-site).

**Q532.** What does a VPN gateway need on the VNet?
**A:** A GatewaySubnet.

**Q533.** Does a VPN use the public internet?
**A:** Yes, but the traffic is encrypted.

**Q534.** What is the main limitation of a VPN versus ExpressRoute?
**A:** Variable internet latency and lower guaranteed bandwidth.

**Q535.** What do you need on-premises for site-to-site?
**A:** A compatible VPN device or software gateway with a public IP.

---

## 5.6 Azure ExpressRoute

**Q536.** What is Azure ExpressRoute?
**A:** A private, dedicated connection between your on-premises network and Azure through a connectivity provider.

**Q537.** Does ExpressRoute traffic cross the public internet?
**A:** No.

**Q538.** What are the benefits of ExpressRoute?
**A:** More reliability, higher speed, lower latency, and better security than internet-based connections.

**Q539.** Who provides the ExpressRoute circuit?
**A:** A connectivity provider (telecom or exchange provider).

**Q540.** Is ExpressRoute encrypted by default?
**A:** Not by default, since it is private. You can add encryption such as MACsec or IPsec VPN over it.

**Q541.** Which service suits large data transfers and consistent performance: VPN or ExpressRoute?
**A:** ExpressRoute.

**Q542.** Which is cheaper to set up: VPN or ExpressRoute?
**A:** VPN.

**Q543.** Which connectivity model is typical for a hybrid cloud needing predictable bandwidth?
**A:** ExpressRoute.

**Q544.** Can ExpressRoute reach Microsoft 365 and Azure public services?
**A:** Yes, via Microsoft peering and private peering.

**Q545.** What is ExpressRoute Direct?
**A:** A direct 10 Gbps or 100 Gbps connection to Microsoft's global network at peering locations.

**Q546.** Can you use VPN as a backup for ExpressRoute?
**A:** Yes, a common failover design.

---

## 5.7 Azure DNS

**Q547.** What is Azure DNS?
**A:** A hosting service for DNS domains that provides name resolution using Azure infrastructure.

**Q548.** What does DNS do?
**A:** Translates domain names (like contoso.com) into IP addresses.

**Q549.** Does Azure DNS sell domain names?
**A:** No. It hosts DNS zones; use a registrar (or App Service Domains) to buy domains.

**Q550.** What is a DNS zone?
**A:** A container for DNS records for a domain.

**Q551.** Name common DNS record types.
**A:** A, AAAA, CNAME, MX, TXT, NS, and SOA.

**Q552.** What is an A record?
**A:** Maps a name to an IPv4 address.

**Q553.** What is a CNAME record?
**A:** Maps a name to another name (alias).

**Q554.** What is an MX record?
**A:** Directs email to mail servers.

**Q555.** What is Azure Private DNS?
**A:** DNS name resolution inside VNets without custom DNS servers.

**Q556.** Can Azure DNS be managed with RBAC and activity logs?
**A:** Yes.

**Q557.** What does Azure DNS use for high availability?
**A:** A global network of anycast DNS name servers.

**Q558.** Can Azure DNS be managed using CLI, PowerShell, and the portal?
**A:** Yes.

---

## 5.8 Public and Private Endpoints

**Q559.** What is a public endpoint?
**A:** A service address reachable over the internet via a public IP.

**Q560.** What is a private endpoint?
**A:** A network interface with a private IP in your VNet that connects you privately to an Azure service.

**Q561.** What technology powers private endpoints?
**A:** Azure Private Link.

**Q562.** What is the benefit of a private endpoint?
**A:** Traffic stays on the Microsoft backbone and the service is not exposed to the public internet.

**Q563.** What is a service endpoint?
**A:** A VNet feature that extends the VNet identity to Azure services over an optimized route, while the service keeps its public IP.

**Q564.** Private endpoint or service endpoint: gives the service a private IP in your VNet?
**A:** Private endpoint.

**Q565.** Which is more secure: public endpoint or private endpoint?
**A:** Private endpoint.

**Q566.** Can an on-premises network reach a private endpoint?
**A:** Yes, through VPN or ExpressRoute.

**Q567.** Which Azure services support private endpoints?
**A:** Many PaaS services, such as Storage, SQL Database, and Key Vault.

**Q568.** What do you commonly need to make private endpoint names resolve?
**A:** A private DNS zone.

**Q569.** What is Private Link service?
**A:** Lets you expose your own service to other VNets privately.

---

## 5.9 Load Balancing and Traffic Routing

**Q570.** What is Azure Load Balancer?
**A:** A layer 4 (TCP/UDP) load balancer that distributes traffic across healthy VMs.

**Q571.** What is Azure Application Gateway?
**A:** A layer 7 (HTTP/HTTPS) regional load balancer with WAF and URL-based routing.

**Q572.** What is Azure Front Door?
**A:** A global, layer 7 entry point with CDN, WAF, and fast failover for web apps.

**Q573.** What is Azure Traffic Manager?
**A:** A DNS-based global traffic load balancer that routes users to the best endpoint.

**Q574.** Layer 4 or layer 7: Azure Load Balancer?
**A:** Layer 4.

**Q575.** Layer 4 or layer 7: Azure Application Gateway?
**A:** Layer 7.

**Q576.** Regional or global: Application Gateway?
**A:** Regional.

**Q577.** Regional or global: Azure Front Door?
**A:** Global.

**Q578.** Which service routes at the DNS level?
**A:** Traffic Manager.

**Q579.** Which service does URL path-based routing?
**A:** Application Gateway (and Front Door).

**Q580.** What is a health probe?
**A:** A check that tells a load balancer which backends are healthy.

**Q581.** What is a Content Delivery Network (CDN)?
**A:** A distributed network of servers that caches content close to users for speed.

**Q582.** What does Azure NAT Gateway do?
**A:** Provides outbound internet connectivity for a subnet using static public IPs.

**Q583.** What is Azure ExpressRoute versus Front Door in one line?
**A:** ExpressRoute is private connectivity to Azure; Front Door is global web traffic routing.

**Q584.** A company needs to route users to the nearest region's web app. Which service?
**A:** Azure Front Door or Traffic Manager.

**Q585.** A company wants to protect a regional web app from SQL injection. Which service?
**A:** Application Gateway with WAF.
