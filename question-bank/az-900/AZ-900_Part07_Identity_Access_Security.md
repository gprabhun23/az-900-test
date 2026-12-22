# Part 07 — Azure Identity, Access, and Security (Skill Group 2, continued)

**Covers:** Microsoft Entra ID · Entra Domain Services · SSO · MFA · passwordless · external identities · Conditional Access · Azure RBAC · Zero Trust · defense in depth · Microsoft Defender for Cloud

---

## 7.1 Microsoft Entra ID (Directory Services)

**Q701.** What is Microsoft Entra ID?
**A:** Microsoft's cloud-based identity and access management service (formerly Azure Active Directory).

**Q702.** What was Microsoft Entra ID previously called?
**A:** Azure Active Directory (Azure AD).

**Q703.** What does Entra ID let users sign in to?
**A:** Microsoft 365, the Azure portal, and thousands of SaaS apps, plus your own apps.

**Q704.** What is a tenant?
**A:** A dedicated, trusted instance of Entra ID that represents an organization.

**Q705.** What is a directory?
**A:** The store of users, groups, devices, and apps in a tenant.

**Q706.** Is Entra ID the same as on-premises Active Directory Domain Services?
**A:** No. Entra ID is cloud-based and uses modern protocols; AD DS uses Kerberos/NTLM/LDAP.

**Q707.** Which protocols does Entra ID use?
**A:** OAuth 2.0, OpenID Connect, SAML, and WS-Federation.

**Q708.** Which services does Entra ID provide?
**A:** Authentication, single sign-on, application management, device management, and more.

**Q709.** What are Entra ID licensing tiers?
**A:** Free, P1, and P2 (plus Microsoft Entra Suite add-ons).

**Q710.** Which tier introduces Conditional Access?
**A:** P1.

**Q711.** Which tier adds Privileged Identity Management and Identity Protection?
**A:** P2.

**Q712.** What is Microsoft Entra Connect?
**A:** A tool that synchronizes on-premises Active Directory identities to Entra ID.

**Q713.** What is hybrid identity?
**A:** Using the same identities on-premises and in the cloud.

**Q714.** What is password hash synchronization?
**A:** Syncing a hash of on-premises password hashes to Entra ID so users sign in with the same password.

**Q715.** What is self-service password reset (SSPR)?
**A:** A feature that lets users reset their own passwords, reducing helpdesk calls.

**Q716.** What is a group in Entra ID?
**A:** A collection of users or devices used to assign access in bulk.

**Q717.** What is a service principal?
**A:** An identity for an app or service to access Azure resources.

**Q718.** What is a managed identity?
**A:** An automatically managed service principal for Azure resources, with no credentials to store.

**Q719.** What are app registrations?
**A:** Entries that register an application in Entra ID so it can use identity features.

**Q720.** What is a device identity in Entra ID?
**A:** A device registered, joined, or hybrid joined so it can be managed and used in access policies.

**Q721.** What is Privileged Identity Management (PIM)?
**A:** A service for just-in-time, time-bound, approval-based elevation of privileged roles.

**Q722.** What is Microsoft Entra ID Protection?
**A:** A service that detects and responds to identity risks such as leaked credentials and risky sign-ins.

**Q723.** What are security defaults?
**A:** A free set of baseline settings (such as requiring MFA) to protect tenants.

---

## 7.2 Microsoft Entra Domain Services

**Q724.** What is Microsoft Entra Domain Services?
**A:** A managed domain service providing domain join, group policy, LDAP, and Kerberos/NTLM without running your own domain controllers.

**Q725.** Why use Entra Domain Services?
**A:** To run legacy apps that need traditional AD features in Azure without managing domain controllers.

**Q726.** Who manages the domain controllers in Entra Domain Services?
**A:** Microsoft.

**Q727.** Does Entra Domain Services replace Entra ID?
**A:** No. It extends Entra ID with managed AD DS features.

**Q728.** Which protocols does Entra Domain Services support that Entra ID does not?
**A:** LDAP, Kerberos, and NTLM.

**Q729.** Can VMs be domain-joined to Entra Domain Services?
**A:** Yes.

**Q730.** Is Entra Domain Services required for all Azure deployments?
**A:** No, only for legacy domain-dependent workloads.

**Q731.** Can you apply Group Policy with Entra Domain Services?
**A:** Yes.

**Q732.** Entra ID, Entra Domain Services, or on-premises AD for a legacy app needing LDAP in Azure with minimal admin?
**A:** Entra Domain Services.

---

## 7.3 Authentication Methods: SSO, MFA, Passwordless

**Q733.** What is authentication?
**A:** Proving who you are.

**Q734.** What is authorization?
**A:** Determining what you are allowed to do.

**Q735.** Which comes first, authentication or authorization?
**A:** Authentication.

**Q736.** What is single sign-on (SSO)?
**A:** Signing in once to access multiple apps without logging in again.

**Q737.** What is the benefit of SSO?
**A:** Fewer passwords, better user experience, and centralized control.

**Q738.** What is multifactor authentication (MFA)?
**A:** Requiring two or more verification methods to sign in.

**Q739.** What are the three factor categories?
**A:** Something you know, something you have, and something you are.

**Q740.** Give an example of "something you know".
**A:** A password or PIN.

**Q741.** Give an example of "something you have".
**A:** A phone, a security key, or an authenticator app.

**Q742.** Give an example of "something you are".
**A:** A fingerprint or face scan (biometrics).

**Q743.** Why is MFA effective?
**A:** Even if a password is stolen, the attacker still needs another factor.

**Q744.** What is passwordless authentication?
**A:** Signing in without a password, using methods such as biometrics, security keys, or the Authenticator app.

**Q745.** Name passwordless options in Microsoft's ecosystem.
**A:** Windows Hello for Business, Microsoft Authenticator, and FIDO2 security keys.

**Q746.** What is Windows Hello for Business?
**A:** Biometric or PIN-based sign-in tied to a specific device.

**Q747.** What is a FIDO2 security key?
**A:** A physical device that provides strong, phishing-resistant sign-in.

**Q748.** Is a password plus a security question true MFA?
**A:** No. Both are "something you know".

**Q749.** Is a password plus an SMS code MFA?
**A:** Yes (know plus have), though SMS is weaker than app or key-based methods.

**Q750.** Which is more secure: password only or passwordless?
**A:** Passwordless.

**Q751.** What attack does MFA reduce most?
**A:** Credential theft and password-based attacks.

**Q752.** What is a verification code from Microsoft Authenticator?
**A:** A time-based one-time code, or a push notification you approve.

---

## 7.4 External Identities

**Q753.** What are Microsoft Entra External Identities?
**A:** Ways to let people outside your organization (partners, customers) securely access your apps and resources.

**Q754.** What is B2B collaboration?
**A:** Inviting external users as guests to use their own identity to access your resources.

**Q755.** Does a B2B guest need a new password for your tenant?
**A:** No. They sign in with their own existing identity.

**Q756.** What is B2C (customer identity)?
**A:** Letting customers sign up and sign in to your consumer-facing apps with social or local accounts.

**Q757.** Which option lets a supplier access a SharePoint site?
**A:** B2B collaboration.

**Q758.** Which option suits a public mobile app with millions of customers?
**A:** External ID for customers (B2C).

**Q759.** Can guests sign in using Google or other social accounts?
**A:** Yes, with supported identity providers.

**Q760.** Where do B2B guest users appear?
**A:** In your directory as guest users.

**Q761.** Can you control what guest users can access?
**A:** Yes, with RBAC, groups, and Conditional Access.

---

## 7.5 Microsoft Entra Conditional Access

**Q762.** What is Conditional Access?
**A:** A policy engine that grants or blocks access based on signals, such as user, device, location, and risk.

**Q763.** Conditional Access policies are essentially what kind of statements?
**A:** If-then statements: if conditions are met, then enforce controls.

**Q764.** Give examples of signals.
**A:** User or group, location, device state, application, and real-time risk.

**Q765.** Give examples of decisions.
**A:** Allow access, block access, or require MFA, a compliant device, or password change.

**Q766.** Which license is required for Conditional Access?
**A:** Microsoft Entra ID P1 or higher.

**Q767.** Scenario: require MFA when signing in from outside the corporate network. Which feature?
**A:** Conditional Access.

**Q768.** Scenario: block sign-ins from specific countries. Which feature?
**A:** Conditional Access (location condition).

**Q769.** Is Conditional Access evaluated before or after first-factor authentication?
**A:** After first-factor sign-in succeeds.

**Q770.** Does Conditional Access replace MFA?
**A:** No. It decides when to require MFA and other controls.

**Q771.** What does "report-only mode" do?
**A:** Evaluates a policy and logs the result without enforcing it.

---

## 7.6 Azure Role-Based Access Control (RBAC)

**Q772.** What is Azure RBAC?
**A:** An authorization system that manages who has access to Azure resources and what they can do.

**Q773.** What are the three parts of a role assignment?
**A:** Security principal, role definition, and scope.

**Q774.** What is a security principal?
**A:** A user, group, service principal, or managed identity that requests access.

**Q775.** What is a role definition?
**A:** A collection of permissions (what can be done).

**Q776.** What is scope in RBAC?
**A:** The boundary the assignment applies to: management group, subscription, resource group, or resource.

**Q777.** Is RBAC inherited?
**A:** Yes, from parent scopes to child scopes.

**Q778.** What are the four fundamental built-in roles?
**A:** Owner, Contributor, Reader, and User Access Administrator.

**Q779.** What can an Owner do?
**A:** Full access to all resources, including assigning roles.

**Q780.** What can a Contributor do?
**A:** Create and manage all resource types but cannot grant access to others.

**Q781.** What can a Reader do?
**A:** View resources only.

**Q782.** What can a User Access Administrator do?
**A:** Manage user access to Azure resources (assign roles).

**Q783.** Can you create custom roles?
**A:** Yes.

**Q784.** Are RBAC permissions additive?
**A:** Yes, a user gets the combined permissions of all assigned roles.

**Q785.** What is the principle of least privilege?
**A:** Give users only the access they need to do their job.

**Q786.** What is the difference between RBAC and Azure Policy?
**A:** RBAC controls what users can do. Policy controls what resources can be like.

**Q787.** What is the difference between Entra roles and Azure roles?
**A:** Entra roles manage the directory (users, apps). Azure roles manage Azure resources.

**Q788.** Which scope gives the broadest access: resource or subscription?
**A:** Subscription.

**Q789.** A user needs to restart VMs only in one resource group. How to grant minimal access?
**A:** Assign a role such as Virtual Machine Contributor at the resource group scope.

**Q790.** What is a deny assignment?
**A:** A rule that blocks specific actions even if a role assignment grants them (created by Azure itself, for example for managed applications).

**Q791.** What is just-in-time access?
**A:** Granting elevated permissions only when needed and for a limited time.

---

## 7.7 Zero Trust

**Q792.** What is Zero Trust?
**A:** A security model that assumes no implicit trust and verifies every access request.

**Q793.** What is the Zero Trust motto?
**A:** Never trust, always verify.

**Q794.** What are the three Zero Trust guiding principles?
**A:** Verify explicitly, use least-privilege access, and assume breach.

**Q795.** What does "verify explicitly" mean?
**A:** Authenticate and authorize using all available data, such as identity, location, device health, and risk.

**Q796.** What does "use least-privilege access" mean?
**A:** Limit access with just-in-time and just-enough access.

**Q797.** What does "assume breach" mean?
**A:** Design as if attackers are already inside: segment networks, encrypt, and monitor.

**Q798.** Does Zero Trust treat the corporate network as automatically safe?
**A:** No.

**Q799.** Which Zero Trust pillars exist?
**A:** Identities, devices, applications, data, infrastructure, and networks.

**Q800.** Which Azure features support Zero Trust?
**A:** Conditional Access, MFA, RBAC, Defender for Cloud, and network segmentation.

**Q801.** Is Zero Trust a product you buy?
**A:** No. It is a strategy and set of principles.

---

## 7.8 Defense in Depth

**Q802.** What is defense in depth?
**A:** A layered security strategy that slows attackers and protects data even if one layer fails.

**Q803.** What are the layers of defense in depth?
**A:** Physical, identity and access, perimeter, network, compute, application, and data.

**Q804.** Which layer controls who can reach the datacenter buildings?
**A:** Physical security.

**Q805.** Which layer uses MFA and Conditional Access?
**A:** Identity and access.

**Q806.** Which layer uses DDoS protection and firewalls at the edge?
**A:** Perimeter.

**Q807.** Which layer uses network segmentation and NSGs?
**A:** Network.

**Q808.** Which layer secures VMs with patching and endpoint protection?
**A:** Compute.

**Q809.** Which layer uses secure coding and secret management?
**A:** Application.

**Q810.** Which layer uses encryption of stored data?
**A:** Data.

**Q811.** What is the innermost layer, the one being protected?
**A:** Data.

**Q812.** Why use layers instead of one strong control?
**A:** Because any single control can fail.

---

## 7.9 Microsoft Defender for Cloud

**Q813.** What is Microsoft Defender for Cloud?
**A:** A cloud-native security tool that assesses your security posture and protects workloads.

**Q814.** What two main capabilities does it provide?
**A:** Cloud security posture management (CSPM) and cloud workload protection (CWPP).

**Q815.** What does CSPM do?
**A:** Finds misconfigurations and gives recommendations to harden your environment.

**Q816.** What does CWPP do?
**A:** Detects and responds to threats on workloads such as servers, containers, and databases.

**Q817.** What is the Secure Score?
**A:** A measure of your security posture, where a higher score means fewer risks.

**Q818.** What is a security recommendation?
**A:** A suggested action to improve security, for example enabling MFA or closing an open port.

**Q819.** Does Defender for Cloud protect only Azure resources?
**A:** No. It also covers on-premises and other clouds such as AWS and GCP.

**Q820.** What is a security alert?
**A:** A notification of a detected threat on a resource.

**Q821.** Is the free tier of Defender for Cloud enough for threat protection?
**A:** The free tier provides posture features; enhanced protection requires paid Defender plans.

**Q822.** Which service provides unified security management and threat protection across hybrid and multicloud?
**A:** Microsoft Defender for Cloud.

**Q823.** Which tool tells you a VM has a management port open to the internet?
**A:** Defender for Cloud (security recommendation).

**Q824.** What is Microsoft Sentinel?
**A:** A cloud-native SIEM and SOAR for collecting, detecting, investigating, and responding to threats.

**Q825.** Defender for Cloud or Sentinel: tells you your configuration weaknesses?
**A:** Defender for Cloud.

**Q826.** What is Azure Key Vault?
**A:** A secure store for secrets, keys, and certificates.

**Q827.** Why use Key Vault instead of storing passwords in code?
**A:** It centralizes secrets with access control and auditing, reducing leaks.

**Q828.** What is Azure Information Protection / Microsoft Purview Information Protection for?
**A:** Classifying and protecting documents and emails through labels and encryption.
