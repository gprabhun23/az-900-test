# Part 06 — Azure Storage Services and Migration (Skill Group 2, continued)

**Covers:** storage services · storage tiers · redundancy · storage account options and types · AzCopy · Storage Explorer · Azure File Sync · Azure Migrate · Azure Data Box

---

## 6.1 Storage Accounts

**Q586.** What is an Azure storage account?
**A:** A container that holds your Azure Storage data objects (blobs, files, queues, tables) under a unique namespace.

**Q587.** What are the naming rules for a storage account?
**A:** 3 to 24 characters, lowercase letters and numbers only, globally unique.

**Q588.** Why must a storage account name be globally unique?
**A:** It forms part of the public URL, such as mystorage.blob.core.windows.net.

**Q589.** What is the recommended storage account type for most scenarios?
**A:** Standard general-purpose v2.

**Q590.** What is a premium block blob account for?
**A:** Workloads needing low latency and high transaction rates for blobs.

**Q591.** What is a premium file shares account for?
**A:** High-performance SMB/NFS file shares.

**Q592.** What is a premium page blobs account for?
**A:** High-performance page blobs, such as VM disks.

**Q593.** What performance tiers exist for storage accounts?
**A:** Standard (HDD-based) and Premium (SSD-based).

**Q594.** Does a storage account have a region?
**A:** Yes, you choose the region when creating it.

**Q595.** What are the endpoints of a storage account?
**A:** A unique URL for each service: blob, file, queue, table, and dfs.

**Q596.** Is data in Azure Storage encrypted at rest by default?
**A:** Yes, using 256-bit AES encryption.

**Q597.** Can you encrypt with your own keys?
**A:** Yes, customer-managed keys in Azure Key Vault.

**Q598.** What is a shared access signature (SAS)?
**A:** A signed URL that gives limited, time-bound access to storage resources.

**Q599.** What are storage account access keys?
**A:** Powerful credentials that give full access to the account; protect and rotate them.

**Q600.** Which is safer to share with an external user: SAS or account key?
**A:** SAS (limited scope and expiry).

**Q601.** Can Microsoft Entra ID be used to authorize access to blobs?
**A:** Yes, with RBAC.

**Q602.** What is soft delete?
**A:** A feature that retains deleted data for a set period so it can be recovered.

**Q603.** What is the maximum capacity of a storage account?
**A:** Very large (petabyte scale); exact quotas vary, so know it is highly scalable.

**Q604.** What is the redundancy default for a new standard storage account in the portal?
**A:** Geo-redundant storage (GRS) is the typical default.

---

## 6.2 Azure Storage Services (Comparing)

**Q605.** Name the core Azure Storage data services.
**A:** Blob, Files, Queue, Table, and Disk storage.

**Q606.** What is Azure Blob Storage?
**A:** Massively scalable object storage for unstructured data like images, video, documents, and backups.

**Q607.** Name the three types of blobs.
**A:** Block blobs, append blobs, and page blobs.

**Q608.** What are block blobs best for?
**A:** Text and binary files such as documents and media.

**Q609.** What are append blobs best for?
**A:** Logging data, because you can only add to the end.

**Q610.** What are page blobs best for?
**A:** Random-access data like VM disks.

**Q611.** What is Azure Files?
**A:** Fully managed file shares in the cloud accessible via SMB and NFS.

**Q612.** When would you use Azure Files?
**A:** Replacing or extending on-premises file servers and shared drives.

**Q613.** What is Azure Queue Storage?
**A:** A messaging store for large numbers of messages that decouple app components.

**Q614.** What is Azure Table Storage?
**A:** A NoSQL key-value store for structured, non-relational data.

**Q615.** What are Azure managed disks?
**A:** Block-level storage volumes used with VMs.

**Q616.** What is Azure Data Lake Storage Gen2?
**A:** Blob storage with a hierarchical namespace designed for big data analytics.

**Q617.** Which service is used for VM operating system disks?
**A:** Azure managed disks.

**Q618.** Which service stores unstructured data like images for a website?
**A:** Blob Storage.

**Q619.** Which service stores messages between apps?
**A:** Queue Storage.

**Q620.** Which service suits a lift-and-shift of a shared file server?
**A:** Azure Files.

**Q621.** What protocols does Azure Files support?
**A:** SMB and NFS (and REST).

**Q622.** Can you mount an Azure file share on-premises?
**A:** Yes, over SMB 3.x with proper network access.

**Q623.** Which Azure storage option is a NoSQL key-value store?
**A:** Table Storage (also Cosmos DB for Table API).

**Q624.** Which storage service suits streaming large video files?
**A:** Blob Storage.

---

## 6.3 Storage Access Tiers

**Q625.** What are the blob access tiers?
**A:** Hot, Cool, Cold, and Archive.

**Q626.** What is the Hot tier for?
**A:** Frequently accessed data: highest storage cost, lowest access cost.

**Q627.** What is the Cool tier for?
**A:** Infrequently accessed data stored for at least 30 days.

**Q628.** What is the Cold tier for?
**A:** Rarely accessed data stored for at least 90 days.

**Q629.** What is the Archive tier for?
**A:** Rarely accessed data stored for at least 180 days, with the lowest storage cost and highest access cost.

**Q630.** Is archive data available immediately?
**A:** No. It is offline and must be rehydrated first, which can take hours.

**Q631.** What is rehydration?
**A:** Moving a blob from Archive back to Hot or Cool so it can be read.

**Q632.** Which tier has the cheapest storage cost?
**A:** Archive.

**Q633.** Which tier has the cheapest access cost?
**A:** Hot.

**Q634.** Which tiers can be set at the account level as the default?
**A:** Hot and Cool.

**Q635.** Can Archive be the account default?
**A:** No. It is set per blob.

**Q636.** What is lifecycle management?
**A:** Rules that automatically move blobs between tiers or delete them based on age or last access.

**Q637.** Data is accessed daily. Which tier?
**A:** Hot.

**Q638.** Backup copies are rarely read and must be kept for seven years. Which tier?
**A:** Archive.

**Q639.** What is an early deletion charge?
**A:** A fee when you delete or move data before the tier's minimum retention period.

**Q640.** Can you change the tier of a blob after upload?
**A:** Yes.

**Q641.** Why is tiering a cost-management tool?
**A:** It aligns storage cost with how often data is used.

---

## 6.4 Storage Redundancy

**Q642.** Why does Azure replicate your storage data?
**A:** To protect against hardware failures, outages, and disasters.

**Q643.** What is locally redundant storage (LRS)?
**A:** Three copies of your data within a single datacenter in the primary region.

**Q644.** What is zone-redundant storage (ZRS)?
**A:** Three copies spread across three availability zones in the primary region.

**Q645.** What is geo-redundant storage (GRS)?
**A:** LRS in the primary region plus asynchronous copies in the paired secondary region (also LRS).

**Q646.** What is geo-zone-redundant storage (GZRS)?
**A:** ZRS in the primary region plus LRS in the secondary region.

**Q647.** What is read-access GRS (RA-GRS)?
**A:** GRS with read access to the secondary region.

**Q648.** What is RA-GZRS?
**A:** GZRS with read access to the secondary region.

**Q649.** How many copies does LRS keep?
**A:** Three.

**Q650.** How many total copies does GRS keep?
**A:** Six (three in each region).

**Q651.** Which option is cheapest?
**A:** LRS.

**Q652.** Which option protects against a datacenter failure but not a region outage?
**A:** ZRS.

**Q653.** Which options protect against a regional outage?
**A:** GRS, GZRS, and their read-access versions.

**Q654.** Which option protects against both zone and region failures?
**A:** GZRS (or RA-GZRS).

**Q655.** Which options let you read data from the secondary even when the primary is up?
**A:** RA-GRS and RA-GZRS.

**Q656.** Is replication to the secondary region synchronous?
**A:** No, asynchronous.

**Q657.** Which option does not protect against a datacenter-level disaster?
**A:** LRS.

**Q658.** Which redundancy best balances cost and zone protection for a single region?
**A:** ZRS.

**Q659.** What is the highest-durability option?
**A:** GZRS and RA-GZRS (16 nines).

**Q660.** What is the stated durability of LRS?
**A:** At least 99.999999999% (11 nines) over a year.

**Q661.** What is the stated durability of ZRS?
**A:** At least 99.9999999999% (12 nines).

**Q662.** What is the stated durability of GRS?
**A:** At least 16 nines.

**Q663.** Can you change the redundancy of an existing storage account?
**A:** Yes, in most cases.

**Q664.** Is the secondary region copy usable for failover?
**A:** Yes, you can initiate an account failover.

**Q665.** Which redundancy type for data residency inside one datacenter only?
**A:** LRS.

---

## 6.5 Moving Files: AzCopy, Storage Explorer, and File Sync

**Q666.** What is AzCopy?
**A:** A command-line utility for copying data to and from Azure Storage.

**Q667.** What can AzCopy copy between?
**A:** Local file systems, Azure Storage accounts, and other clouds like Amazon S3.

**Q668.** Is AzCopy a GUI or command-line tool?
**A:** Command-line.

**Q669.** What is Azure Storage Explorer?
**A:** A free standalone GUI app to manage Azure Storage data on Windows, macOS, and Linux.

**Q670.** Which tool gives a graphical interface to upload and download blobs?
**A:** Azure Storage Explorer.

**Q671.** What is Azure File Sync?
**A:** A service that syncs on-premises Windows Server file shares with Azure Files, with cloud tiering.

**Q672.** What does cloud tiering do in Azure File Sync?
**A:** Keeps frequently used files on the local server and moves less-used files to Azure, leaving a pointer.

**Q673.** What is the benefit of Azure File Sync?
**A:** A local-speed file server with central cloud storage and backup.

**Q674.** What does AzCopy authenticate with?
**A:** Microsoft Entra ID or a SAS token.

**Q675.** Which tool automates repeated, scripted bulk uploads?
**A:** AzCopy.

**Q676.** Which tool would a non-technical user prefer to browse storage?
**A:** Storage Explorer.

**Q677.** A company wants to keep Windows file servers on-premises but extend capacity to Azure. Which service?
**A:** Azure File Sync.

**Q678.** Can the Azure portal upload files to storage?
**A:** Yes, but it is limited for large transfers.

**Q679.** What is Azure Import/Export service?
**A:** A service to ship your own disk drives to an Azure datacenter to import or export large data.

---

## 6.6 Migration: Azure Migrate and Azure Data Box

**Q680.** What is Azure Migrate?
**A:** A central hub of tools to discover, assess, and migrate on-premises servers, databases, VDI, and web apps to Azure.

**Q681.** What can Azure Migrate assess?
**A:** Readiness, sizing, and estimated cost of moving workloads.

**Q682.** Which workloads can Azure Migrate move?
**A:** Servers (VMware, Hyper-V, physical), databases, web apps, and virtual desktops.

**Q683.** What is Azure Data Box?
**A:** A physical device Microsoft ships to you to transfer large amounts of data offline to Azure.

**Q684.** When should you use Data Box?
**A:** When transferring data over the network would take too long or the bandwidth is limited.

**Q685.** What are the Data Box product types?
**A:** Data Box Disk, Data Box, and Data Box Heavy (plus Data Box Gateway for online transfer).

**Q686.** Which Data Box is the largest capacity?
**A:** Data Box Heavy (about 1 PB).

**Q687.** Which Data Box is for small amounts, using SSDs?
**A:** Data Box Disk (up to roughly 40 TB).

**Q688.** Is the data on a Data Box encrypted?
**A:** Yes, with AES 256-bit encryption.

**Q689.** What is the process for Data Box?
**A:** Order, receive the device, copy data, ship it back, and Microsoft uploads to your storage account.

**Q690.** Azure Migrate or Data Box for assessing whether VMs can move to Azure?
**A:** Azure Migrate.

**Q691.** Azure Migrate or Data Box for moving 500 TB with poor connectivity?
**A:** Data Box.

**Q692.** What is Azure Database Migration Service?
**A:** A service that migrates databases to Azure with minimal downtime.

**Q693.** What does a "migration" strategy of rehost mean?
**A:** Lift and shift with no code changes.

**Q694.** What is Azure Site Recovery?
**A:** A disaster recovery service that replicates VMs to a secondary region or site.

**Q695.** What is Azure Backup?
**A:** A service that backs up VMs, files, and databases to the cloud.

---

## 6.7 Databases Often Paired with Storage (Quick Review)

**Q696.** What is Azure SQL Database?
**A:** A managed relational database PaaS based on SQL Server.

**Q697.** What is Azure Cosmos DB?
**A:** A globally distributed, multi-model NoSQL database with low latency.

**Q698.** Which service is a managed MySQL or PostgreSQL option in Azure?
**A:** Azure Database for MySQL and Azure Database for PostgreSQL.

**Q699.** What is SQL Managed Instance?
**A:** A PaaS database with near-100% SQL Server compatibility for easy migration.

**Q700.** Which service is best for storing JSON documents globally with low latency?
**A:** Azure Cosmos DB.
