> “Plans are worthless, but planning is everything.”
> Dwight D. Eisenhower, November 14, 1957 [1]

# Unwritten Worlds Game Studios — Disaster Recovery Plan and Policy
Kelvin Williams | Saint Francis University | CSA 332 • Exam 3
Dr. Kevin Slonka | December 6, 2026

## Introduction

A couple of years after graduating from Saint Francis University in 2028 with a degree in cybersecurity, I found
myself in a position I had worked toward throughout my academic career. With the help of an outstanding
letter of recommendation from my former professor, Dr. Slonka, I secured a rewarding position at Unwritten
Worlds, an independent video game development studio.
After gaining experience within the company, I was promoted to IT Security Manager. Our first game had been
successful, and the studio was developing its second major title. During my initial assessment, however, I
realized that our backup procedures had not kept pace with the growth of the company. A single disaster could
put years of development and hard work at risk. I decided to address that weakness by developing a disaster
recovery plan that protects our data and gives us a reliable way to recover.

## Company background and data requirements

Our studio has approximately 150 employees in Development, Art and Animation, Human Resources, IT,
Quality Assurance and Administration. We operate from one headquarters and develop single-player games. I
estimate 12 TB of active production data and propose 20 TB of usable SSD storage, leaving 8 TB for growth.
These figures are planning assumptions rather than measured workloads.

## Part 1: Backup procedure

### 1.1 Data distribution and backup strategy

```mermaid
pie showData
  title Production data distribution (12 TB)
  "Artwork, textures, audio and animations" : 6
  "Previous game assets" : 2
  "Source code" : 1.5
  "Game builds and QA" : 1
  "Internal systems and databases" : 1
  "HR and administration" : 0.5
```

*Figure 1. How our 12 TB of production data is distributed (web recreation).*

| Data category | Estimated storage | % of total |
|---|---:|---:|
| Artwork, textures, audio and animations | 6 TB | 50.0% |
| Previous game assets | 2 TB | 16.7% |
| Source code | 1.5 TB | 12.5% |
| Game builds and QA | 1 TB | 8.3% |
| Internal systems and databases | 1 TB | 8.3% |
| HR and administration | 0.5 TB | 4.2% |
| **Total** | **12 TB** | **100%** |

Assuming a 2% daily change rate, our systems generate approximately 240 GB of changed data daily, or an
average of 40 GB every four hours. Changes may be uneven, so these figures are estimates for capacity
planning.
I will adopt the 3-2-1-1-0 strategy: at least three copies of data, two types of storage media, one offsite copy,
one offline or immutable copy, and zero detected errors in recovery verification. Our design goes beyond the
minimum by maintaining four copies, using both immutable cloud storage and offline magnetic tape.

## Part 1: Backup architecture

### 1.2 Backup locations and media

| Copy / location | Physical and virtual storage | Schedule / retention |
|---|---|---|
| 1. Headquarters | Windows Server 2025 VMs on Hyper-V; SSD storage | Live production data |
| 2. Headquarters | Dedicated hardened Linux repository; XFS on enterprise HDDs | Every 4 hours; 30 days |
| 3. Offsite cloud | Amazon S3 Standard object storage; geographically separate AWS region | Nightly; 90 days |
| 4. Offsite vault | Encrypted LTO-9 cartridges, physically removed from tape library | Monthly; 12 months |

I propose a headquarters in Pennsylvania, an AWS region in Oregon, a warm site in Ohio and an independent
tape vault in Texas. These locations are fictional planning choices and separate the recovery resources from the
headquarters and one another. The warm site is not counted as a backup because it is a destination for
restoring our systems.
To better illustrate how our backup strategy works, I have included the following diagram. It shows where each
copy of our data is stored, how often backups are performed, and how we can recover our data should a
disaster occur.

```mermaid
flowchart LR
  P["Production: Hyper-V / SSD"] -->|Every 4 hours| L["Hardened Linux repository / HDD"]
  L -->|Nightly backup copy| C["Encrypted immutable S3 / 90 days"]
  L -->|Monthly full| T["Encrypted LTO-9 / offline vault"]
  L -. "Local recovery" .-> R["Clean recovery environment"]
  C -. "Restore" .-> W["Warm recovery site"]
  T -. "Restore" .-> W
  W --> V["Recovery verification"]
  R --> V
```

*Figure 2. Our Backup Architecture (web recreation). The warm site is a recovery destination, not an additional backup copy.*

## Part 1: Backup configuration

### 1.3 Local backup configuration

I will deploy Veeam Backup & Replication 13 on a dedicated backup management system outside the
production domain. In Backup Infrastructure, I will add a hardened Linux repository with a dedicated XFS
volume and use single-use deployment credentials. I will enable immutability for 14 days, disable unnecessary
remote access after deployment and isolate the repository on a backup VLAN. [2]
The Hyper-V backup job will cover all production VMs, including the file server, domain controllers, databases
and development systems. I will configure a four-hour periodic schedule, 30-day retention, incremental
backups and weekly synthetic full backups. Application-aware processing will be enabled for supported
applications. Backup failures will alert IT and require immediate follow-up. [3]

### 1.4 Local storage sizing

| Requirement | Calculation | Capacity |
|---|---|---:|
| Full backups | 6 × 12 TB | 72 TB |
| Incremental changes | 37 × 0.24 TB | 8.88 TB |
| Estimated planning usage | | 80.88 TB |
| Remaining capacity | | 29.12 TB |
| **Usable repository capacity** | | **110 TB** |

I have budgeted six full backups and 37 days of changes to allow for backup-chain overlap and working space.
This is a conservative estimate without relying on XFS Fast Clone, compression or deduplication. Actual
consumption must be measured, especially as production data grows. Usable capacity is after disk redundancy;
raw disk capacity must be higher.

### 1.5 Offsite cloud configuration

In the AWS console, I will create a dedicated private S3 bucket in us-west-2 with Versioning and Object Lock
enabled. I will leave bucket default retention disabled and avoid external lifecycle rules that could interfere
with Veeam. In Veeam, I will add the S3 object storage repository, enable immutability for the entire backup
retention period, and create a periodic backup copy job that runs nightly after the local backup completes.
Retention will be 90 days. Veeam manages the object-level retention using compliance-mode locks. [4–6]
At the assumed 240 GB/day change rate, a basic capacity estimate is 12 TB plus 21.6 TB of changes over 90
days, or 33.6 TB before overhead, retention extensions or savings. I will budget for at least 40 TB initially and
monitor actual usage. The first full copy is much larger than the nightly incremental copies.
A dedicated 1 Gbps connection with an assumed usable throughput of 500 Mbps could transfer 240 GB in
about 64 minutes or 12 TB in about 53 hours, before other overhead. I will schedule initial seeding outside
business hours and provision a faster recovery connection at the warm site.

## Part 1: Recovery and verification

### 1.6 Offline tape configuration

In Veeam, I will create a GFS (Grandfather-Father-Son) tape media pool with monthly retention of 12 months
and configure a Backup to Tape job to produce a monthly full. LTO-9 has 18 TB native capacity per cartridge, so
a 12 TB full should fit without depending on compression. I will maintain at least 12 monthly cartridges and
spare media, using additional cartridges as data grows. [7, 8]
After each job, IT will verify the tape, eject it, record its barcode and transfer it to the independent vault in a
sealed container. The vault will control temperature, humidity and physical access. Tapes must remain
disconnected until an authorized recovery or scheduled test requires them.

### 1.7 Recovery objectives and warm site

| Recovery source | Target RPO | Target RTO |
|---|---|---|
| Local backup | 4 hours | 8 hours |
| Cloud backup | 24 hours | 48 hours |
| Offline tape | 1 month | 72 hours |

The RPO is the acceptable data loss measured in time, and the RTO is the acceptable time to restore service.
These targets apply to successful, known-clean backups; ransomware may require an older restore point. Our
warm site will have compatible Hyper-V hosts, storage, a tape drive, isolated recovery networking and a
proposed 2 Gbps internet link. At an effective 1 Gbps, transferring 12 TB alone takes about 27 hours, leaving
time for restoration and validation within the 48-hour target. Tests must confirm the actual RTO.

### 1.8 Testing and operational responsibilities

I will configure weekly Veeam SureBackup recovery verification for Hyper-V VMs in an isolated virtual lab,
checking boot, heartbeat, network and application function where supported. IT will inspect daily job results,
perform a monthly sample restore from the cloud and tape, and conduct a quarterly recovery exercise at the
warm site. Verification errors will be treated as unresolved incidents until corrected and retested. Zero
detected errors is a verification objective, not a guarantee that every backup is malware-free. [9]
As IT Security Manager, I am responsible for this policy. Backup administrators monitor jobs and perform
authorized restores. Department managers verify their restored data. Recovery exercises will record elapsed
time, backup age, failures and corrective actions. I will review the policy annually and after significant
infrastructure changes or incidents.

## Part 1: Disaster recovery scenarios

### Scenario 1: CryptoLocker infects the file server

I will isolate the server from the network, preserve relevant evidence and investigate the infection. IT will
identify the most recent known-clean local restore point, rebuild the affected server in a clean environment
and restore the files using Veeam. We will scan recovered data, verify file permissions, address the attack
vector and reset compromised credentials before reconnecting the system. The target is four hours of data loss
or less and restoration within eight hours, assuming a suitable recovery point.

### Scenario 2: CryptoLocker spreads to every server, including the backup server

I will assume that production and local backup systems cannot be trusted. We will use the warm site, install a
clean Veeam system and recover its encrypted configuration or import the cloud backups. We will retrieve the
decryption credentials independently of the compromised domain. S3 Object Lock preserves protected versions
even if the cloud account credentials are misused. We will select a clean restore point, recover identity services
and critical VMs, and test each system before reconnecting it. If necessary, the offline tapes provide a separate
recovery path. The cloud target is 24-hour RPO and 48-hour RTO; older clean points may increase loss.

### Scenario 3: Our office building is destroyed

The live servers and local repository may both be lost. I will activate the warm site and restore from S3, starting
with networking, Active Directory, DNS and critical services, followed by source code, game assets, databases
and other departmental systems. If S3 is unavailable, IT will retrieve tapes and restore them using the
compatible tape drive. Employees will reconnect only after the restored environment has been verified. The
proposed recovery targets are the same as in the preceding scenario.

### Scenario 4: Our offsite storage location is destroyed

If the tape vault is destroyed, headquarters and S3 remain available. If the cloud region is lost, headquarters
and the tape vault remain available. Production may continue without interruption, but I will declare degraded
backup protection, establish replacement offsite storage, create and verify a new full copy and confirm that the
strategy again satisfies its redundancy requirements.

## Part 2: Security of backup data

> “Security is a process, not a product.”
> Bruce Schneier, The Process of Security [10]

Protecting the availability of our data is only one part of the policy. Our backups contain copies of confidential
employee records and proprietary game assets, which means every copy must receive appropriate access
controls. I will apply least privilege, encryption, separation of duties and monitoring throughout the backup
infrastructure.

### 2.1 Scenario 5: Developer attempts to access HR

I will create separate Active Directory security groups for each department. For HR, I will create HR_Users and
assign the group Modify permission on the HR NTFS folder and Change permission on the SMB share. I will
grant designated HR data owners and approved administrators only the additional rights required for their
responsibilities. I will remove broad permissions inherited from the parent directory and confirm Developers
and Domain Users are not granted access. SYSTEM and required backup and administrative permissions will
remain intact. [11]
For a developer attempting to open the HR share, both share and NTFS permissions will be evaluated. The
developer will receive Access Denied unless an authorized group grants access. I will enable Advanced Audit
Policy > Object Access > Audit File System and configure a SACL on the HR folder for failed access attempts.
Security logs will be sent to a separate log collector for investigation. I will test access using an ordinary
developer account.
I will also enable BitLocker on supported production storage volumes using XTS-AES 256 and securely escrow
recovery keys. BitLocker protects data on stolen disks, but it does not replace NTFS permissions on a running
server. SMB encryption will be required for the HR share to protect data in transit.

### 2.2 Scenario 6: Malicious insider attempts to access backup files

The hardened repository will not participate in the production Active Directory domain or offer ordinary
employee file shares. Firewall rules will allow only required backup traffic from approved Veeam components.
Administrative access will be restricted to a dedicated management network and authorized backup personnel
with separate accounts and MFA where supported. I will disable unused services, restrict physical access and
forward administrative activity logs to an independent log collector. [2]
In the Veeam Hyper-V backup job, I will open Storage > Advanced > Storage and turn on Enable backup file
encryption. I will select a strong, unique company-controlled encryption password before the first backup.
Veeam encrypts the backup using AES-256; I will also enable encryption for backup configuration files. A staff
member who somehow obtains a raw backup file cannot read it without the required credentials. [3, 12]
Immutability protects the backup files against premature deletion or alteration but does not by itself prevent
reading. I will restrict restore privileges separately from ordinary backup monitoring. HR-related restores will
require approval from an HR data owner and the security manager. A privileged insider with decryption or
restore access remains a risk; separation of duties and logging reduce that risk.

## Part 2: Security of backup data (continued)

### 2.3 Scenario 7: Provider employee attempts to steal and sell data

I will enable all four S3 Block Public Access settings, use a dedicated AWS backup account and restrict IAM
permissions to the required Veeam repository operations on the designated bucket. Administrative users will
use MFA. I will require TLS for data transfer and enable CloudTrail S3 data-event logging for the bucket, sending
logs to a separately protected account. [6, 13]
Most importantly, I will not rely solely on Amazon’s server-side encryption. In the Veeam backup copy job, I will
open the Target step, select Advanced job settings and the Storage tab, enable backup file encryption, and
select a different company-controlled encryption password. Encryption must be enabled on the copy job itself
because Veeam can decrypt the source backup blocks during a copy. The backup data must be encrypted on
our side before it is sent to Amazon. [12, 14]
A malicious cloud-provider employee who acquires our stored backup objects would obtain encrypted data
without our decryption credentials. Object Lock is a separate integrity and availability control: it prevents
premature deletion or overwrite of protected object versions, but does not prevent someone from reading
encrypted objects. This design reduces the risk of disclosure, provided our encryption credentials remain
secure.

### 2.4 Offline tape security

In the Veeam GFS media pool settings, I will enable Use encryption and select a separate, strong company-
controlled encryption password. With supported tape drives, I will use the native hardware encryption
supported by Veeam. I will verify that the exported media is encrypted and test recovery on a compatible drive.
[7, 15]
The tape vault will not receive decryption credentials. Each tape will be barcoded, tracked in the media
inventory and moved using tamper-evident containers with a chain-of-custody record. Authorized IT personnel
will approve any retrieval. If someone at the vault steals or sells a cartridge, its contents should remain
unreadable without the necessary keys. At the end of retention, expired tapes will be securely erased or
physically destroyed using approved procedures.

### 2.5 Encryption credential management

I will maintain unique credentials for local backup, cloud backup, tape encryption and Veeam configuration
recovery. They will be generated using an approved password manager and held in a company-controlled
secure vault independent of the production domain and AWS backup account. A sealed emergency recovery
copy will be kept separately from the backup media, accessible only through an authorized two-person process.
Historical passwords must remain recoverable for as long as the associated backups exist.
I will create a daily encrypted Veeam configuration backup and place a recoverable copy outside headquarters,
along with the documented software version, repository identifiers, recovery instructions and secure access
procedures. The recovery team will test access to these materials from the warm site. Losing our encryption
credentials could make otherwise healthy backups permanently unusable. [16]

## Conclusion

When I began evaluating our studio’s infrastructure, my concern was not only whether we had backups, but
whether those backups would still be available and secure when we needed them. By implementing the 3-2-1-
1-0 strategy, we can recover from ransomware, a compromised backup server or the loss of a physical location.
Encryption and access controls also protect our data from unauthorized employees and storage providers.
No individual technology can guarantee that our company will never experience a disaster. What matters is
that we have independent recovery options, that we protect the information in each copy, and that we
regularly demonstrate our ability to recover. This policy gives our company a practical starting point for
accomplishing those goals.

## Planning assumptions for review

The graduation, recommendation, employment, company and locations are fictional future context. Data
volume, change rate, capacities, recovery targets and bandwidth are estimates, not tested results. Exact
licensing, hardware sizing, compatibility, AWS costs and recovery speeds require validation before
implementation. The technical references reflect the software documentation available at the time of this
assignment, not a prediction of future versions.

## Policy administration

Policy owner: IT Security Manager. Proposed effective year: 2030. Review cycle: annually, after major
infrastructure changes, or following a significant incident. All recovery targets must be validated through
testing before production approval.

## References

[1] Eisenhower, D. D. (1957). Remarks at the National Defense Executive Reserve Conference.
https://www.presidency.ucsb.edu/node/233951

[2] Veeam. Hardened Repository.
https://helpcenter.veeam.com/docs/vbr/userguide/hardened_repository.html?ver=13

[3] Veeam. Hyper-V Backup Job Storage Settings; Job Schedule.
https://helpcenter.veeam.com/docs/vbr/userguide/backup_job_advanced_storage_hv_web.html?ver=13
https://helpcenter.veeam.com/docs/vbr/userguide/backup_job_schedule_hv_web.html

[4] Veeam. Enabling Immutability.
https://helpcenter.veeam.com/docs/vbr/userguide/immutability_os_enable.html?ver=13

[5] Veeam. Backup Copy Modes; Backup Copy Window.
https://helpcenter.veeam.com/docs/vbr/userguide/backup_copy_modes.html
https://helpcenter.veeam.com/docs/vbr/userguide/backup_copy_schedule.html

[6] AWS. Locking Objects with Object Lock.
https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html

[7] Veeam. GFS Backup to Tape; GFS Optional Media Pool Settings.
https://helpcenter.veeam.com/docs/vbr/userguide/gfs_jobs.html
https://helpcenter.veeam.com/docs/vbr/userguide/add_gfs_media_pool_optional.html

[8] LTO Program. LTO-9 Technology.
https://www.lto.org/lto-9-2/

[9] Veeam. Recovery Verification for Microsoft Hyper-V.
https://helpcenter.veeam.com/docs/vbr/userguide/recovery_verification_overview_hv.html

[10] Schneier, B. (2000). The Process of Security.
https://www.schneier.com/essays/archives/2000/04/the_process_of_secur.html

[11] Microsoft. Active Directory Security Groups.
https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups

[12] Veeam. How Backup Data Encryption Works; Backup Copy Storage Settings.
https://helpcenter.veeam.com/docs/vbr/userguide/encryption_hiw.html
https://helpcenter.veeam.com/docs/vbr/userguide/backup_copy_settings_storage.html

[13] AWS. Security Best Practices for Amazon S3.
https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html

[14] Veeam. Encrypting Backup Copy Jobs.
https://helpcenter.veeam.com/docs/vbr/userguide/encrypting_backup_copy_jobs.html

[15] Veeam. Tape Encryption.
https://helpcenter.veeam.com/docs/vbr/userguide/encryption_tape.html?ver=13

[16] Veeam. Scheduling Configuration Backups.
https://helpcenter.veeam.com/docs/vbr/userguide/vbr_config_schedule.html

---
© 2030 Unwritten Worlds Game Studios. Fictional academic policy, v1.0 draft. The original Word report uses a company logo and custom graphics; this web edition contains the report text, tables and recreated diagrams. All company and career events are hypothetical; this is a design exercise, not a deployed system.
