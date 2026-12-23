# AZ-305 Part 202 — Identity, Authentication, Authorization and Secrets Design

**Covers:** Microsoft Entra ID tenants and editions, hybrid identity (Connect Sync, Cloud Sync, PHS, PTA, AD FS), Domain Services, B2B and External ID, Conditional Access, MFA, passwordless, Identity Protection, PIM, managed identities, workload identity federation, app registrations, OAuth2/OIDC/SAML, Azure RBAC and ABAC, on-premises access, Key Vault, Managed HSM, rotation, customer-managed keys, App Configuration and Verified ID.

---

## 2.1 Microsoft Entra ID Tenants, Editions and Governance

**Q3159.** What is a Microsoft Entra tenant, and how does it relate to Azure subscriptions?
**A:** A tenant is a dedicated, isolated instance of Entra ID that represents an organization and holds its users, groups and apps. Each Azure subscription trusts exactly one tenant for authentication, but one tenant can be trusted by many subscriptions.

**Q3160.** A company wants to move an Azure subscription to a different Entra tenant. What is the key side effect to plan for?
**A:** Changing the subscription directory removes existing Azure RBAC role assignments and breaks managed identities, because those principals live in the old tenant. Plan to recreate assignments and identities in the new tenant.

**Q3161.** Which Entra ID edition is the minimum for Conditional Access?
**A:** Entra ID P1. Free only offers security defaults, which cannot be customized and cannot be combined with Conditional Access policies.

**Q3162.** Which Entra ID edition is required for Identity Protection and Privileged Identity Management?
**A:** Entra ID P2 (or Entra ID Governance, which builds on it). P1 gives Conditional Access but not risk-based policies or just-in-time role activation.

**Q3163.** What does Microsoft Entra ID Governance add beyond P1 and P2?
**A:** It adds identity governance capabilities such as lifecycle workflows, entitlement management with access packages, access reviews and automated joiner-mover-leaver processes. Use it when the requirement is managing who has access over time, not just authenticating them.

**Q3164.** A company must automate onboarding and offboarding tasks (create accounts, assign groups, remove access on leaving) driven by HR data. Which capability fits?
**A:** Entra ID Governance lifecycle workflows, combined with HR-driven inbound provisioning. Writing custom scripts to do this is more administrative effort and harder to audit.

**Q3165.** What is an access package in entitlement management?
**A:** A bundle of resources (groups, apps, SharePoint sites) that users or external guests can request, with approval workflows and automatic expiry. It replaces ad hoc, never-expiring access grants.

**Q3166.** How do you make sure project guests and employees do not keep access forever?
**A:** Use access reviews (and expiring access packages) in Entra ID Governance so owners or the users themselves periodically recertify access. Without recertification, access accumulates.

**Q3167.** What are Entra administrative units used for?
**A:** They scope Entra directory roles to a subset of users, groups or devices, such as one region or business unit. They solve delegation without granting tenant-wide roles like User Administrator.

**Q3168.** An organization wants a help desk team to reset passwords only for users in one country. What is the least-privilege design?
**A:** Create an administrative unit for that country's users and assign the Helpdesk Administrator role scoped to it. A tenant-wide role would over-grant.

**Q3169.** How many Global Administrators should a tenant have, and how should emergency access be handled?
**A:** Keep Global Administrators few (Microsoft suggests fewer than five) and create two cloud-only emergency access (break-glass) accounts. Protect them with phishing-resistant methods, exclude them from Conditional Access policies that could lock everyone out, and alert on their use.

**Q3170.** Why should break-glass accounts be cloud-only with the onmicrosoft.com domain?
**A:** They must work even if federation, sync or on-premises infrastructure is down. Accounts that depend on AD FS or synced identities would fail in exactly the outage you built them for.

**Q3171.** What is the difference between Entra roles and Azure RBAC roles?
**A:** Entra roles manage directory objects such as users, groups and app registrations, while Azure RBAC roles manage Azure resources at management group, subscription, resource group or resource scope. Global Administrator does not automatically grant access to Azure resources.

**Q3172.** A Global Administrator needs temporary control over all subscriptions in the tenant after the last Owner left. What can they do?
**A:** Enable "Access management for Azure resources" (elevate access), which grants User Access Administrator at the root scope. Then assign themselves a proper role and remove the elevation.

**Q3173.** What is cross-tenant synchronization used for?
**A:** It automates creating and updating B2B users from one Entra tenant into another tenant in the same organization (for example after a merger). It avoids manual invitations and is not meant for external partners.

**Q3174.** A holding company with several Entra tenants wants employees to collaborate across them with minimal friction. What should it configure?
**A:** A multitenant organization with cross-tenant synchronization and cross-tenant access settings. This provisions users as B2B members rather than requiring separate invitations.

**Q3175.** What do cross-tenant access settings control?
**A:** They define inbound and outbound B2B collaboration and B2B direct connect rules per organization, including trusting the partner's MFA and device claims. Use them to limit which external tenants your users can collaborate with.

**Q3176.** How can you prevent your users from signing in to unapproved external tenants from corporate devices?
**A:** Use tenant restrictions v2. It blocks sign-ins to non-allowed tenants and works with Global Secure Access or a corporate proxy.

## 2.2 Hybrid Identity: Sync and Authentication Methods

**Q3177.** What is the difference between Entra Connect Sync and Entra Cloud Sync?
**A:** Connect Sync is a full-featured server-based engine installed on-premises, while Cloud Sync uses lightweight cloud-managed provisioning agents. Cloud Sync is simpler and supports disconnected forests, but lacks some Connect Sync features.

**Q3178.** When is Entra Cloud Sync the better choice?
**A:** For multi-forest or disconnected environments (such as after acquisitions) and when you want low infrastructure with multiple agents for high availability. It is not suitable when you need advanced features such as device writeback or complex filtering and attribute flows.

**Q3179.** Which sign-in method is the simplest and recommended by default for hybrid identity?
**A:** Password hash synchronization. It has no on-premises dependency at sign-in time, needs no extra infrastructure, and enables leaked credential detection.

**Q3180.** How does password hash sync store the password in the cloud?
**A:** It synchronizes a hash of the on-premises password hash, not the password itself, and it is not reversible to the original password. Sync occurs roughly every two minutes.

**Q3181.** What does pass-through authentication do?
**A:** Entra ID hands the password validation to on-premises lightweight agents that check it directly against Active Directory, using only outbound connections. Passwords or hashes are never stored in the cloud for this flow.

**Q3182.** A company has a policy that password validation must occur on-premises against AD, and it wants the least infrastructure. What do you recommend?
**A:** Pass-through authentication with at least three agents for availability. AD FS would also work, but it adds farm and proxy servers to run.

**Q3183.** What should you enable alongside pass-through authentication for resilience?
**A:** Password hash sync as a fallback (and for leaked credential detection) plus multiple PTA agents. Otherwise an on-premises outage blocks all cloud sign-ins.

**Q3184.** When is federation with AD FS still justified?
**A:** When you have requirements that managed authentication cannot meet, such as an existing third-party MFA or on-premises smart card scenario that cannot move to Entra features. Otherwise Microsoft recommends migrating off AD FS because of its operational burden.

**Q3185.** What does Entra certificate-based authentication let you do that previously pushed customers toward AD FS?
**A:** It provides native smart card and certificate sign-in directly against Entra ID without federation. That removes a common reason to keep AD FS.

**Q3186.** What is the risk of staying on federation when the AD FS farm goes down?
**A:** All federated users lose cloud sign-in because Entra ID depends on the AD FS farm to authenticate. Managed methods like PHS avoid that single dependency.

**Q3187.** What is seamless single sign-on and when does it work?
**A:** It silently signs in users on domain-joined devices on the corporate network by using Kerberos, with no extra prompts. It works with PHS or PTA but not with federation.

**Q3188.** What should be done periodically for seamless SSO?
**A:** Roll over the Kerberos decryption key of the AZUREADSSOACC computer account (every 30 days is recommended). Otherwise a long-lived key weakens security.

**Q3189.** What is a hybrid Entra joined device?
**A:** A Windows device joined to on-premises AD and also registered with Entra ID. It is appropriate when machines still need Group Policy and on-premises resource access with cloud SSO.

**Q3190.** Compare Entra joined, hybrid joined and Entra registered devices.
**A:** Entra joined devices are cloud-only corporate devices, hybrid joined devices are in both AD and Entra, and registered devices are personal (BYOD) devices that only get a lightweight identity. Pick based on ownership and whether AD dependence remains.

**Q3191.** A company wants to retire its domain controllers eventually and manage laptops with Intune. Which join type is the target?
**A:** Entra join, which needs no line of sight to a domain controller. Hybrid join keeps the AD dependency you are trying to remove.

**Q3192.** What does Entra Connect Health provide?
**A:** Monitoring and alerting for Connect Sync, AD FS and AD DS health, including sync errors and sign-in insights. Use it to meet monitoring requirements for the hybrid identity components.

**Q3193.** What is a staging server in Entra Connect Sync?
**A:** A second Connect Sync server in staging mode that imports and syncs but does not export. It is the supported way to get disaster recovery and to test configuration changes, because only one server can be active.

**Q3194.** Why can you not simply run two active Entra Connect Sync servers for high availability?
**A:** Only one active server per tenant is supported, since two would conflict when exporting. Use a staging server and fail over manually.

**Q3195.** What does password writeback enable?
**A:** It writes password changes and self-service resets made in the cloud back to on-premises AD. Self-service password reset with writeback requires at least Entra ID P1.

**Q3196.** How often does Connect Sync run delta synchronization by default?
**A:** Every 30 minutes. A manual delta sync can be triggered with PowerShell when you need changes sooner.

**Q3197.** A company needs users in AD forests with no network connectivity to each other synced to a single tenant, with the least effort. What do you suggest?
**A:** Entra Cloud Sync with a provisioning agent in each forest. Connect Sync requires a single server that can reach all forests.

## 2.3 Entra Domain Services and AD DS in Azure

**Q3198.** What does Microsoft Entra Domain Services provide?
**A:** Managed domain controllers offering LDAP, Kerberos, NTLM and Group Policy for legacy apps without you operating DCs. It is one-way synced from Entra ID.

**Q3199.** A lift-and-shift app needs LDAP binds and Kerberos but the company does not want to patch domain controllers. What do you recommend?
**A:** Entra Domain Services in the VNet where the VM workload runs. Deploying AD DS on VMs would add patching, backup and replication management.

**Q3200.** When must you use AD DS on Azure VMs instead of Entra Domain Services?
**A:** When you need schema extensions, domain or enterprise admin rights, or full control of forest and domain design. Domain Services does not allow those.

**Q3201.** What is a limitation of changes made directly in an Entra Domain Services managed domain?
**A:** Synchronization is one-way from Entra ID, so objects created in the managed domain do not flow back to Entra ID. Manage identities in Entra ID or on-premises AD instead.

**Q3202.** Cloud-only users were created before Domain Services was enabled and cannot sign in with Kerberos or NTLM. Why?
**A:** The required password hashes are generated only when the user changes their password after Domain Services is enabled. Have the users reset their passwords.

**Q3203.** How do you let a managed domain trust an existing on-premises forest?
**A:** Create a one-way outbound forest trust from the managed domain (resource forest) to the on-premises domain. It lets on-premises users access resources in the managed domain.

**Q3204.** How is availability handled for Entra Domain Services?
**A:** The service deploys two domain controllers per managed domain and you can add replica sets in additional regions. You do not manage the DCs themselves.

**Q3205.** Extending on-premises AD DS to Azure with additional domain controllers on VMs is best for which situation?
**A:** When workloads in Azure need to authenticate locally with the same domain and low latency, and the organization is willing to manage DCs. Place DCs in a separate subnet and, ideally, in an availability zone or set.

## 2.4 B2B Collaboration and External ID

**Q3206.** What is Entra B2B collaboration?
**A:** It lets you invite external users as guests who sign in with their own identity (work account, Microsoft account, Google, one-time passcode) to access your resources. You avoid creating and managing their credentials.

**Q3207.** What is the difference between B2B collaboration and B2B direct connect?
**A:** Collaboration creates a guest object in your directory, whereas direct connect creates a mutual trust with no guest object and currently works for Teams shared channels. Pick direct connect only for shared channel scenarios.

**Q3208.** A partner's users must access an internal SharePoint site with the partner controlling their own MFA. How do you reduce duplicate MFA prompts?
**A:** Configure cross-tenant access settings to trust MFA claims from the partner tenant. Without this, guests are prompted again in your tenant.

**Q3209.** What is the current direction for customer-facing (CIAM) identity in Azure?
**A:** Microsoft Entra External ID for customers, using an external tenant. Azure AD B2C stopped accepting new customer sign-ups as of May 1, 2025, though existing B2C tenants remain supported.

**Q3210.** A company is starting a new consumer web app needing social sign-in and branded sign-up flows. What do you recommend?
**A:** Entra External ID in an external tenant with user flows. Choosing Azure AD B2C for a new project is the wrong choice because new B2C tenants can no longer be created.

**Q3211.** What is the difference between a workforce tenant and an external tenant?
**A:** A workforce tenant manages employees and partners, while an external tenant is a separate configuration used for customer and citizen-facing apps. They separate customer identities from corporate identities.

**Q3212.** How is External ID billed for guests and customers?
**A:** Based on monthly active users, with a free tier of the first 50,000 MAU. This is more economical than per-user licensing for large external populations.

**Q3213.** How do you apply different Conditional Access to guests versus employees?
**A:** Target guest or external user types in the policy assignments, for example requiring MFA for all guests. A single broad policy would treat both populations the same.

**Q3214.** How do you limit which domains can be invited as B2B guests?
**A:** Configure external collaboration settings with an allow list or deny list of domains, and restrict who can invite. Doing this at the tenant level is simpler than reviewing individual invitations.

**Q3215.** Which sign-in options can external customers use in External ID?
**A:** Email with one-time passcode or password, and social providers such as Google and Facebook, plus custom OIDC and SAML federation. Custom branding and authentication flows are configurable.

**Q3216.** What are custom authentication extensions in External ID used for?
**A:** They call your own REST API at defined points in sign-up and sign-in, for example to validate input or add claims to the token. Use them instead of building a custom identity layer.

**Q3217.** What happens to guest accounts when a partner employee leaves their company?
**A:** The guest account remains in your tenant unless removed, though the user can no longer authenticate with the disabled home account. Use access reviews to clean up stale guests.

## 2.5 Conditional Access, MFA, Passwordless and Identity Protection

**Q3218.** What is Conditional Access in one sentence?
**A:** It is Entra's policy engine that evaluates signals (user, location, device, app, risk) and enforces decisions such as block, require MFA or require a compliant device. It is the control point of a Zero Trust sign-in design.

**Q3219.** If two Conditional Access policies apply to a sign-in and one blocks while another grants with MFA, what happens?
**A:** The sign-in is blocked. All applicable policies must be satisfied and a block always wins.

**Q3220.** How do you safely test a new Conditional Access policy before enforcing it?
**A:** Use report-only mode and review impact in the sign-in logs or the Conditional Access insights workbook. Turning it on directly risks locking out users.

**Q3221.** Which accounts should always be excluded from broad Conditional Access policies?
**A:** The emergency access (break-glass) accounts, and these should be monitored by alerts. Excluding regular admins instead would weaken security.

**Q3222.** A company wants MFA only when users sign in from outside corporate locations, at the least cost. What do you configure?
**A:** A Conditional Access policy requiring MFA for all users, excluding named locations marked as trusted. This requires Entra ID P1.

**Q3223.** What are named locations?
**A:** Definitions of IP ranges or countries that Conditional Access can include or exclude, optionally marked as trusted. Use them to express corporate network or geo-blocking conditions.

**Q3224.** Only compliant, Intune-managed devices should access Microsoft 365 apps. Which Conditional Access grant control fits?
**A:** Require device to be marked as compliant. Requiring MFA alone does not prove device health.

**Q3225.** How does Conditional Access differ from Azure RBAC?
**A:** Conditional Access decides whether and how a user may authenticate to an app, while RBAC decides what an authenticated principal can do on Azure resources. They are complementary.

**Q3226.** What are authentication strengths in Conditional Access?
**A:** Named sets of allowed authentication method combinations, such as phishing-resistant MFA, that a policy can require. Use them for admins and sensitive apps instead of accepting any MFA.

**Q3227.** Which authentication methods count as phishing-resistant?
**A:** FIDO2 security keys, passkeys, Windows Hello for Business and certificate-based authentication. SMS and voice codes are not phishing-resistant.

**Q3228.** Why is number matching important in Microsoft Authenticator?
**A:** It requires the user to enter a displayed number into the app, which reduces approval fatigue (MFA push bombing). It is enforced for Authenticator push notifications.

**Q3229.** What is Windows Hello for Business?
**A:** A passwordless, device-bound credential unlocked with a PIN or biometric, backed by a TPM. The key never leaves the device, so there is no shared secret to phish.

**Q3230.** What is a FIDO2 security key best used for?
**A:** Phishing-resistant passwordless sign-in for admins, shared or kiosk workers and users without a managed phone or PC. It works across devices and needs no password.

**Q3231.** What is a Temporary Access Pass?
**A:** A time-limited passcode an admin issues so a user can register passwordless methods or recover access. It avoids handing out passwords for onboarding.

**Q3232.** What is the purpose of security defaults?
**A:** A free baseline that enforces MFA registration, blocks legacy authentication and protects privileged actions. Move to Conditional Access once you need custom control, and note that the two cannot be enabled together.

**Q3233.** Why block legacy authentication in Conditional Access?
**A:** Protocols such as IMAP, POP and SMTP basic auth cannot do MFA, so they bypass your MFA requirement and are a common attack path. Block them with a policy targeting legacy client apps.

**Q3234.** What is sign-in frequency in session controls?
**A:** A setting that limits how long a session remains valid before reauthentication is required. Shorter intervals suit high-risk apps, but excessive prompts hurt usability.

**Q3235.** What is continuous access evaluation (CAE)?
**A:** It lets supporting resources revoke access near-real-time on events such as user disablement, password change or location change, instead of waiting for token expiry. It narrows the window in which a stolen token works.

**Q3236.** What does token protection do in Conditional Access?
**A:** It binds sign-in tokens to the device they were issued to, so a stolen token cannot be replayed from another machine. It targets supported Windows clients and apps.

**Q3237.** What does Entra ID Protection detect?
**A:** User risk (for example leaked credentials) and sign-in risk (for example anonymous IP, atypical travel, password spray). It feeds Conditional Access and requires P2.

**Q3238.** What is the recommended remediation for high user risk versus high sign-in risk?
**A:** For user risk, require a secure password change (after MFA); for sign-in risk, require MFA. Both are implemented as risk-based Conditional Access policies.

**Q3239.** Leaked credential detection requires which hybrid configuration?
**A:** Password hash synchronization, because Microsoft compares hashes against leaked credential sets. PTA or federation alone does not support that detection.

**Q3240.** Can Conditional Access protect service principals and workload identities?
**A:** Yes, with Microsoft Entra Workload ID Premium, which allows location-based and risk-based policies for single-tenant service principals. Managed identities are not covered by these policies.

**Q3241.** A company must require MFA for all Azure management operations (portal, CLI, PowerShell). How?
**A:** A Conditional Access policy targeting the Microsoft Azure Management cloud app with an MFA grant control. Per-user MFA settings are harder to manage and less flexible.

**Q3242.** Is per-user MFA the recommended way to enforce MFA?
**A:** No. Conditional Access (or security defaults for Free tenants) is recommended because it is conditional, auditable and supports authentication strengths. Per-user MFA is legacy.

**Q3243.** What is self-service password reset (SSPR) and its licensing note?
**A:** It lets users reset or unlock their own passwords after verification, reducing help desk cost. Cloud-only SSPR is available in lower tiers, while writeback to on-premises AD requires P1.

## 2.6 Privileged Identity Management and Access Governance

**Q3244.** What problem does Privileged Identity Management solve?
**A:** It removes standing privileged access by making roles eligible and requiring activation that is time-bound, justified and optionally approved. Permanent admin assignments are the tempting but risky alternative.

**Q3245.** What is the difference between eligible and active assignments in PIM?
**A:** Eligible means the user must activate the role when needed, while active means the role is usable immediately. Prefer eligible for all privileged roles.

**Q3246.** Which resource types can PIM manage?
**A:** Entra roles, Azure resource roles (management group, subscription, resource group, resource) and PIM for Groups, which governs membership or ownership of groups. This covers directory, Azure and group-based access.

**Q3247.** What settings can you require for PIM role activation?
**A:** MFA or authentication context, justification, ticket information, approval by designated approvers and a maximum duration. Notifications can alert on every activation of sensitive roles.

**Q3248.** A security team needs approval and a 2-hour limit whenever someone gets Owner on the production subscription. What do you configure?
**A:** A PIM role setting for the Owner role at that scope with approval required, a 2-hour maximum activation duration and MFA. Using a permanent Owner assignment defeats the requirement.

**Q3249.** How do you review who still needs privileged roles?
**A:** Run recurring PIM access reviews of role assignments, or access reviews for group and app access in Entra ID Governance. Reviews remove stale access automatically if configured.

**Q3250.** What is PIM for Groups good for?
**A:** One group can be made eligible for a bundle of Entra and Azure roles and its membership activated just in time. It avoids many per-role PIM assignments.

**Q3251.** Can a regular group be assigned to an Entra role?
**A:** Only role-assignable groups can, and these must be created that way (cloud-only, static membership, with restricted management). Dynamic groups cannot be role-assignable.

**Q3252.** What are privileged access groups in design terms?
**A:** Groups that confer privileged roles via PIM for Groups, where owners and members are time-bound and reviewed. Treat them as privileged assets with restricted ownership.

**Q3253.** What is a privileged access workstation strategy?
**A:** Admins perform privileged tasks from hardened, dedicated devices, enforced by Conditional Access using device filters. It limits credential theft from everyday browsing devices.

## 2.7 Managed Identities, Service Principals and Workload Identity

**Q3254.** What is a managed identity?
**A:** An Entra identity for an Azure resource whose credentials are created and rotated by the platform, so there are no secrets in code. It can authenticate to any service that supports Entra authentication.

**Q3255.** When do you choose a system-assigned managed identity?
**A:** When the identity belongs to one resource and should be deleted with it, for example a single web app accessing a single database. It is the simplest option for one-to-one mappings.

**Q3256.** When do you choose a user-assigned managed identity?
**A:** When the identity is shared by several resources, must survive resource deletion, or needs to be pre-authorized before the resource is deployed. It is also the choice for many replicas behind scale sets that need identical access.

**Q3257.** Why are user-assigned identities helpful in IaC deployments?
**A:** You can create the identity and grant RBAC first, then attach it to resources, avoiding timing issues with role assignments for a new system-assigned identity. It also reduces the count of role assignments to manage.

**Q3258.** How many system-assigned and user-assigned managed identities can one resource have?
**A:** One system-assigned identity and multiple user-assigned identities. Both types can be used on the same resource.

**Q3259.** An Azure Function needs to read secrets from Key Vault without storing credentials. What do you do?
**A:** Enable a managed identity on the Function and grant it the Key Vault Secrets User role. A client secret in app settings would still need rotating and protecting.

**Q3260.** Can an on-premises server use an Azure managed identity directly?
**A:** Not directly, but if the server is Azure Arc-enabled it gets a system-assigned managed identity it can use. Otherwise use a service principal with a certificate.

**Q3261.** What is a service principal?
**A:** The identity of an application object in a specific tenant, used by apps and automation to sign in and receive RBAC. It authenticates with a secret, a certificate or a federated credential.

**Q3262.** Which service principal credential is preferred for production?
**A:** Certificates (stored in Key Vault) or, better, federated credentials, because client secrets are easily leaked and expire. Secrets should be short-lived if used at all.

**Q3263.** What is workload identity federation?
**A:** It lets an external workload (GitHub Actions, Kubernetes, other clouds) exchange its trusted external token for an Entra token via a federated identity credential. No secrets are stored or rotated.

**Q3264.** A GitHub Actions pipeline deploys to Azure. How do you remove stored credentials?
**A:** Add a federated credential on an app registration or user-assigned managed identity that trusts the GitHub repository and branch or environment, and use azure/login with OIDC. The old method stored a service principal secret in GitHub.

**Q3265.** How do pods in AKS authenticate to Azure services without secrets?
**A:** Use Microsoft Entra Workload ID, which federates the cluster's OIDC issuer and a Kubernetes service account with an Entra identity. It replaces the deprecated pod-managed identity.

**Q3266.** Which AKS identity option should be used for pods today: pod-managed identity or workload identity?
**A:** Workload identity. Pod-managed identity is deprecated and has scaling and security limitations.

**Q3267.** A multi-tenant SaaS vendor needs its backend to access customers' Azure resources. What identity model fits?
**A:** A multi-tenant app registration whose service principal is created in each customer tenant via admin consent, with customer-granted RBAC. A single-tenant principal cannot be used in other tenants.

**Q3268.** A user-assigned managed identity must access resources in another tenant. What is the supported pattern?
**A:** Use it as a federated credential for a multi-tenant app registration in the other tenant. Managed identities themselves cannot be directly assigned roles across tenants.

**Q3269.** How do managed identities get tokens at runtime?
**A:** The code calls the local identity endpoint (IMDS or the App Service identity endpoint) or uses the Azure Identity library with DefaultAzureCredential. The platform handles the token lifetime.

**Q3270.** What is the benefit of DefaultAzureCredential in the Azure Identity SDK?
**A:** The same code uses developer credentials locally and a managed identity in Azure, without changing code. It avoids separate code paths and embedded secrets.

**Q3271.** Where should an app store the credential for a service principal when a secret is unavoidable?
**A:** In Key Vault, with short expiry and rotation, accessed by a managed identity. Never store it in code, config files or pipeline variables unprotected.

**Q3272.** Which is easier to govern at scale: many service principals with secrets or managed identities?
**A:** Managed identities, since there are no credentials to inventory or rotate and their lifecycle can follow the resource. Prefer them wherever the workload runs on Azure.

## 2.8 App Registrations, Enterprise Applications and Protocols

**Q3273.** What is the difference between an app registration and an enterprise application?
**A:** An app registration is the global application object in its home tenant that defines permissions, redirect URIs and credentials. An enterprise application is the service principal in a tenant, where you manage assignment, SSO and consent.

**Q3274.** Where do you configure user assignment and Conditional Access targeting for a SaaS app in your tenant?
**A:** On the enterprise application (service principal), not the app registration. The registration describes the app, while the enterprise app is its local instance.

**Q3275.** What is the difference between delegated and application permissions?
**A:** Delegated permissions act on behalf of a signed-in user and are limited by that user's rights, while application permissions act as the app itself with no user and generally require admin consent. Use application permissions only for daemons.

**Q3276.** What is admin consent used for?
**A:** It lets an administrator grant permissions for the whole organization, required for application permissions and high-privilege delegated ones. Restricting user consent avoids illicit consent grant attacks.

**Q3277.** What are app roles?
**A:** Roles defined in an app registration that can be assigned to users, groups or service principals and appear in tokens as role claims. They provide application-level authorization without extra code.

**Q3278.** Which protocol handles authentication and which handles authorization: OAuth 2.0 or OpenID Connect?
**A:** OIDC authenticates the user and returns an ID token, while OAuth 2.0 authorizes access to APIs with access tokens. OIDC is built on top of OAuth 2.0.

**Q3279.** When would you choose SAML over OIDC?
**A:** For existing enterprise or SaaS applications that only support SAML 2.0 federation. New apps should use OIDC and OAuth 2.0.

**Q3280.** Which OAuth flow should a single-page app or mobile app use?
**A:** Authorization code flow with PKCE. The implicit flow is discouraged because it exposes tokens in the browser and is not recommended.

**Q3281.** Which flow fits a background daemon service with no user?
**A:** Client credentials flow, using a certificate or federated credential. It issues app-only tokens with application permissions.

**Q3282.** Which flow lets a middle-tier API call a downstream API on behalf of the signed-in user?
**A:** The on-behalf-of flow. It exchanges the incoming user token for a token to the downstream API.

**Q3283.** Which flow suits a device with no browser or keyboard, such as a TV or CLI?
**A:** Device code flow, where the user authenticates on a second device. It is meant for input-constrained devices.

**Q3284.** Which library should developers use to acquire tokens for Entra ID?
**A:** MSAL (Microsoft Authentication Library). ADAL is retired, and hand-rolling token logic increases risk.

**Q3285.** How can you secure a custom API so only callers from certain apps can use it?
**A:** Expose scopes or app roles on the API's registration and require them (validate audience and scope or role in the token). Network isolation alone does not identify the caller.

**Q3286.** How can you add single sign-on to an on-premises or SaaS SAML app and limit it to a group?
**A:** Configure SAML SSO on the enterprise application and enable "Assignment required", assigning only that group. Otherwise any tenant user could sign in.

**Q3287.** What does Entra Application Proxy pre-authentication do?
**A:** It forces users to authenticate with Entra ID, including Conditional Access, before any traffic reaches the internal app. Passthrough would expose the app to unauthenticated requests.

## 2.9 Azure RBAC, Custom Roles, ABAC and Scope

**Q3288.** At which scopes can Azure RBAC roles be assigned?
**A:** Management group, subscription, resource group and individual resource. Assignments are inherited downward to child scopes.

**Q3289.** Are Azure RBAC permissions additive or subtractive across assignments?
**A:** Additive: a principal's effective access is the union of all its role assignments. Only deny assignments can subtract, and you cannot create them directly.

**Q3290.** What are deny assignments and who can create them?
**A:** They block specific actions even if a role assignment allows them. They are created by Azure features such as deployment stacks and managed applications, not by customers directly as a general policy tool.

**Q3291.** What is the difference between Owner, Contributor and User Access Administrator?
**A:** Owner has full access including assigning roles, Contributor manages resources but cannot assign roles, and User Access Administrator only manages access. Use Contributor for deployers to avoid privilege escalation.

**Q3292.** A DevOps team must deploy resources but must not grant access to others. Which built-in role at the resource group scope?
**A:** Contributor. Owner would allow them to assign roles.

**Q3293.** What is the Role Based Access Control Administrator role useful for?
**A:** It manages role assignments without granting resource management, and can be constrained with conditions on which roles and principals may be assigned. It supports safe delegation instead of giving Owner.

**Q3294.** What is the best practice for assigning roles to many people?
**A:** Assign roles to Entra groups, not individuals. This keeps assignment counts under per-subscription limits and makes joiner-leaver changes a group membership operation.

**Q3295.** When do you create a custom Azure role?
**A:** When no built-in role matches the exact permissions needed for least privilege. Define actions, notActions, dataActions and assignable scopes in JSON.

**Q3296.** What is the difference between actions and dataActions in a role definition?
**A:** Actions cover the management plane (such as creating a storage account) and dataActions cover the data plane (such as reading blobs). A control plane role such as Contributor does not automatically grant data access via Entra.

**Q3297.** A user is Contributor on a storage account but gets an authorization failure reading blobs with Entra authentication. Why?
**A:** Contributor has no data actions, so they need a data role such as Storage Blob Data Reader. Management and data planes are authorized separately.

**Q3298.** What is the purpose of AssignableScopes in a custom role?
**A:** It limits where the role can be assigned, for example a particular subscription or management group. Define it at a management group to reuse the role across subscriptions.

**Q3299.** What is Azure attribute-based access control (ABAC)?
**A:** It adds conditions to a role assignment based on attributes of the principal, resource or request, such as blob index tags or container name. It narrows a role without creating many roles or assignments.

**Q3300.** Different teams must read only blobs tagged with their project in the same storage account. What is the lowest-effort design?
**A:** Assign Storage Blob Data Reader with an ABAC condition matching the blob index tag to a principal attribute or fixed value. Creating one storage account or custom role per team is more overhead.

**Q3301.** Where does ABAC differ from Conditional Access?
**A:** ABAC conditions limit what an identity can do on a specific Azure resource after sign-in, whereas Conditional Access governs sign-in conditions. They address different layers.

**Q3302.** How do Azure Policy and Azure RBAC differ?
**A:** Policy governs what resource configurations are allowed regardless of who acts, while RBAC governs who can perform which actions. A Contributor cannot create a resource that Policy denies.

**Q3303.** How do you reuse the same Azure RBAC structure across 40 subscriptions?
**A:** Place the subscriptions under management groups and assign roles at the management group scope. Assigning per subscription creates duplication and drift.

**Q3304.** What affects how many role assignments you can make?
**A:** Subscriptions have a maximum number of role assignments (4,000), so using groups and higher scopes avoids hitting the limit. Per-resource assignments consume the quota quickly.

**Q3305.** What are Entra custom roles and what licensing do they need?
**A:** Custom directory roles built from specific permissions for app registrations and other objects, available with Entra ID P1. Use them when built-in Entra roles are too broad.

**Q3306.** What is the least-privileged Entra role for someone who only registers and manages applications?
**A:** Application Developer (or Application Administrator for broader management). Global Administrator is far too much.

**Q3307.** What is Azure Lighthouse and how does it relate to authorization?
**A:** It lets a service provider manage delegated customer resources from its own tenant using Azure RBAC, without guest accounts in the customer tenant. Customers can revoke the delegation at any time.

**Q3308.** A managed service provider needs to manage customer subscriptions with its own identities and PIM-eligible access. What fits?
**A:** Azure Lighthouse with eligible authorizations. Inviting each engineer as a B2B guest in every customer tenant does not scale.

## 2.10 Access to On-Premises Resources

**Q3309.** What does Entra Application Proxy do?
**A:** It publishes internal web apps to remote users through outbound-only connectors, with Entra pre-authentication, Conditional Access and SSO. No inbound firewall ports or VPN are needed, and it requires P1.

**Q3310.** How does Application Proxy provide SSO to an on-premises Kerberos-based web app?
**A:** The connector uses Kerberos constrained delegation on behalf of the user after Entra authentication. The connector server must be domain-joined.

**Q3311.** Where do Application Proxy connectors run and how do you make them highly available?
**A:** On Windows servers inside the corporate network, deployed in connector groups with at least two connectors. They need outbound access to Azure over HTTPS.

**Q3312.** What is Microsoft Entra Private Access?
**A:** A Global Secure Access zero trust network access service that replaces VPN for private apps over any TCP/UDP port, enforced with Conditional Access. Use it for non-web protocols like SMB or RDP, which Application Proxy does not cover well.

**Q3313.** A company wants to retire its VPN and give remote users per-app access to internal web apps and file shares with Conditional Access. What do you recommend?
**A:** Entra Private Access with connectors in the datacenter (and Application Proxy for web-only apps). A full-tunnel VPN gives broad network access instead of per-app access.

**Q3314.** Which Entra service suits secure access to SaaS and internet destinations with web content filtering?
**A:** Entra Internet Access, part of Global Secure Access. It is an identity-centric secure web gateway.

**Q3315.** How can Entra-authenticated users reach Azure Files over SMB with on-premises AD ACLs?
**A:** Use identity-based authentication for Azure Files with AD DS, Entra Domain Services, or Entra Kerberos for hybrid identities. Storage account keys should not be distributed.

## 2.11 Key Vault, Managed HSM and Dedicated HSMs

**Q3316.** What is Azure Key Vault for?
**A:** Centralized, access-controlled storage and management of secrets, keys and certificates with logging. It keeps secrets out of code and configuration.

**Q3317.** Compare Key Vault Standard and Premium.
**A:** Both store secrets, certificates and software-protected keys, but Premium adds HSM-protected keys. It is multi-tenant, so choose it for HSM-backed keys without single-tenant isolation.

**Q3318.** What is Azure Key Vault Managed HSM?
**A:** A fully managed, highly available, single-tenant HSM service with FIPS 140-3 Level 3 validated HSMs, for keys only. You control the security domain and it uses local RBAC.

**Q3319.** A regulation demands single-tenant, FIPS 140-3 Level 3 HSMs for keys with minimal operations burden. What do you choose?
**A:** Managed HSM. Standard or Premium vaults are multi-tenant, while a customer-run HSM adds management overhead.

**Q3320.** When would you choose Dedicated HSM or Azure Cloud HSM over Managed HSM?
**A:** When you need full administrative control of the HSM and PKCS#11 or similar vendor APIs, usually for lift-and-shift of apps that depend on specific HSM hardware. You then own HSM administration, unlike Managed HSM.

**Q3321.** What is the Managed HSM security domain?
**A:** An encrypted package of the HSM's recovery material, created at activation and protected by quorum keys you hold. Without it you cannot recover the HSM if it is lost.

**Q3322.** Which two permission models exist for Key Vault data plane access?
**A:** Azure RBAC and vault access policies. RBAC is recommended for consistency, per-object scope, PIM and conditions.

**Q3323.** Why is Azure RBAC preferred over access policies for Key Vault?
**A:** It supports fine-grained scopes (vault or individual secret, key or certificate), is centrally audited, works with PIM and ABAC conditions, and uses standard role assignments. Access policies are vault-wide and need vault-level permission to manage.

**Q3324.** Which RBAC role lets an application read secret values?
**A:** Key Vault Secrets User. Key Vault Reader only reads metadata, not secret values.

**Q3325.** Which role is needed to use a key for encrypt and decrypt operations but not manage it?
**A:** Key Vault Crypto User. Crypto Officer manages keys, and Crypto Service Encryption User is intended for services using customer-managed keys.

**Q3326.** What risk exists with the access policy model and Contributor rights?
**A:** A principal with Contributor on the vault (management plane) can modify access policies and grant themselves data access. With RBAC, Contributor cannot assign data roles.

**Q3327.** What is Key Vault soft delete?
**A:** Deleted vaults and objects are retained for a configurable period of 7 to 90 days so they can be recovered. It is always enabled and cannot be turned off.

**Q3328.** What does purge protection add?
**A:** It prevents purging soft-deleted vaults or objects until the retention period ends, even by administrators. Once enabled, it cannot be disabled.

**Q3329.** Why is purge protection a prerequisite for customer-managed key scenarios such as storage and disk encryption?
**A:** Deleting a key permanently would render the encrypted data unrecoverable. Purge protection guarantees a recovery window.

**Q3330.** How can you ensure all new vaults have purge protection enabled?
**A:** Assign an Azure Policy (deny or audit) requiring purge protection on Key Vaults. Manual checks do not scale.

**Q3331.** How do you restrict network access to a Key Vault?
**A:** Disable public access and use private endpoints, or use the firewall with selected networks and service endpoints. Optionally allow trusted Microsoft services.

**Q3332.** What is the "Allow trusted Microsoft services" firewall exception for?
**A:** It lets specific first-party services such as Azure Backup or storage CMK scenarios reach a firewalled vault. It does not open the vault to arbitrary Azure resources.

**Q3333.** How should a VNet-integrated app reach Key Vault with no internet exposure?
**A:** A private endpoint in the VNet with a privatelink.vaultcore.azure.net private DNS zone. The vault's public network access is then disabled.

**Q3334.** How do you design Key Vault for multiple apps and environments?
**A:** Use separate vaults per application, environment and region to limit blast radius, simplify RBAC and avoid throttling limits. One shared vault for everything concentrates risk.

**Q3335.** How is Key Vault protected from regional outages?
**A:** Data is replicated to the paired region (read-only during failover), and you can also back up objects or use separate vaults per region. Premium and Standard replicate within and across regions as documented.

**Q3336.** How does Key Vault log access for auditing?
**A:** Enable diagnostic settings to send AuditEvent logs to Log Analytics, Storage or Event Hubs. Without it you have no record of secret reads.

**Q3337.** How do you get alerts when a secret is nearing expiry?
**A:** Key Vault publishes Event Grid events such as SecretNearExpiry, which can trigger a Logic App, Function or alert. This is the foundation of automated rotation.

## 2.12 Rotation, Customer-Managed Keys, App Configuration and Verified ID

**Q3338.** What is the best way to remove the need for secret rotation for Azure-to-Azure access?
**A:** Use managed identities with Entra authentication, which have no secret. Rotating connection strings and keys is the fallback for services that do not support Entra auth.

**Q3339.** How can you automate rotation of a database password stored in Key Vault?
**A:** Use the Event Grid SecretNearExpiry event to trigger an Azure Function that generates a new credential, updates the database and stores a new secret version. Apps referencing the latest version pick it up.

**Q3340.** How do Key Vault certificates renew automatically?
**A:** Certificates issued by an integrated CA (DigiCert or GlobalSign) or self-signed, with a lifetime action policy, renew automatically. For other CAs you must handle issuance yourself.

**Q3341.** What does automatic key rotation in Key Vault do?
**A:** A rotation policy creates a new key version on a schedule and can notify before expiry. Services using version-less key URIs pick up the new version automatically.

**Q3342.** Why should consumers of customer-managed keys reference the key without a version?
**A:** A version-less URI lets services such as Storage follow rotation automatically. Pinning a version requires manual updates to avoid stale keys.

**Q3343.** What are customer-managed keys (CMK)?
**A:** Keys you control in Key Vault or Managed HSM that wrap the data encryption keys for services such as Storage, SQL TDE and disks. They give control over rotation, revocation and key location versus platform-managed keys.

**Q3344.** What do you need so a storage account can use a CMK in Key Vault?
**A:** A managed identity on the storage account with the Key Vault Crypto Service Encryption User role, plus soft delete and purge protection on the vault. Without the identity, the service cannot wrap or unwrap keys.

**Q3345.** How do Azure managed disks use customer-managed keys?
**A:** Through a disk encryption set that references the key in Key Vault or Managed HSM and is assigned to disks. This supports server-side encryption with CMK.

**Q3346.** What is the difference between encryption at host and Azure Disk Encryption?
**A:** Encryption at host encrypts temp disks and caches on the VM host and works with platform or customer-managed keys. Azure Disk Encryption uses BitLocker or dm-crypt inside the guest OS; encryption at host is the generally preferred approach for new designs.

**Q3347.** What happens to data if you revoke or delete a CMK that a service uses?
**A:** The service can no longer decrypt data, making it inaccessible until access is restored. This is why purge protection and backup are mandatory.

**Q3348.** What are Key Vault references in App Service and Functions?
**A:** App settings with the syntax @Microsoft.KeyVault(SecretUri=...) that the platform resolves using the app's managed identity. Code reads a normal setting and never touches the secret.

**Q3349.** How does Azure App Configuration relate to Key Vault?
**A:** App Configuration holds non-secret settings and feature flags, and can store Key Vault references that point to secrets without containing them. Secrets stay in Key Vault with its own access control.

**Q3350.** Should secrets be stored directly in Azure App Configuration?
**A:** No. Store settings in App Configuration and secrets in Key Vault, linked through Key Vault references, so secrets remain under Key Vault auditing and RBAC.

**Q3351.** Which role lets an app read App Configuration values with a managed identity?
**A:** App Configuration Data Reader. Key Vault references additionally require the app to have access to the referenced secret in Key Vault.

**Q3352.** How do AKS workloads mount Key Vault secrets?
**A:** Use the Azure Key Vault provider for the Secrets Store CSI Driver with workload identity. Secrets are mounted as volumes and optionally synced to Kubernetes secrets.

**Q3353.** What is Microsoft Entra Verified ID?
**A:** A decentralized identity service based on verifiable credentials and DIDs, where an issuer signs claims, a holder stores them in a wallet such as Microsoft Authenticator, and a verifier validates them. It enables identity proofing and credential checks without sharing underlying data.

**Q3354.** A company wants to verify a new remote hire's identity and employment credentials during onboarding. Which Entra capability helps?
**A:** Entra Verified ID, optionally with Face Check, integrated with lifecycle workflows. Manual document handling is slower and riskier.
