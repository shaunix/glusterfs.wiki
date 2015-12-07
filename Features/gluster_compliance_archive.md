Feature
-------

Gluster Compliance/Archive

Summary
-------

This feature is about having WORM-based compliance/archiving solution in glusterfs. It mainly focus on the following

-   **Compliance**: Laws and regulations to access and store intellectual property and confidential information.
-   **WORM/Retention** : Store data in a tamper-proof and secure way & Data accessibility policies
-   **Archive**: Storing data in effectively and efficiently & Disaster-Recovery solution

To address the the above we are proposing the following in glusterfs

-   ***Write Once Read Multiple (WORM) File System***
-   ***WORM Data Maintenance***
-   ***WORM based Data Tiering***

Detailed Description
--------------------

**Write Once Read Multiple (WORM) File System**

::\***WORM/Retention FS**: A file-system that supports immutable(read-only) and undeletable files. Each file have its own worm/retention attribute.

::\***WORM/Retention transition**:: Methods of making a file immutable or non-delete-able or both

::::\* **Manual:: POSIX command**:: Using POSIX command chmod (-w or 444 or equivalent mode.

::::\* **Automatic Retention Transition**(Auto-commit) :: Dormant Files will be converted into WORM files based on Auto-commit Period

::::::\* **Lazy Auto-commit** :: IO Triggered Using timeouts for untouched files. The next IO will cause the transition.

::::::\* **Scheduled Auto-commit** :: Scan Triggered Using timeouts for untouched files. The next scheduled namespace scan will cause the transition. (using a derivative of change log)

::\* **Retention Profiles/Policies** :: Configurable Policies that guide the WORM/Retention behavior. Contains Default Retention Period, Auto-commit Period, Mode of Retention (Enterprise/Compliance),Auto-Deletion, Data Shredding Mode. Its can be on a Volume Level or Directory/Share Level

::\* **Backup ISV Support** :: Exposing the WORM/Retention attributes of a file for Backup.

::\* **Data Storage Options**:: Focus on Data Protection, Storage Efficiency and Data Security for Read-only data

::::\* Replication AFR (Original format)

::::\* Erasure-Coding (stripe with parity)

::::\* Encryption (Encrypted format with key)

**Life cycle of a file in a WORM/Retained filesystem**

![](WORM-Life.png "WORM-Life.png")

**WORM Data Maintenance**

::\***Data Validation/Bitrot Protection**:: Ensuring the data validity of Immutable/Read-only file and safe guarding from bit-rot or any other data corruption.

::::\***Checksum Generation**:: Options on checksum eg:: MD5, SHA1 or SHA256 etc. A self validating checksum store, which resides on the namespace.

::::\***Erasure-Coding**:: Storing data in the Erasure-Coding format.

::\***Data Validation Scan**:: Scheduled scan of Immutable/Read-only files checking for data corruption.

::::\***Error Detection/Report**:: Data Validation scan reports in XML or CSV format

::::\***Error Correction/Heal** :: Healing the corrupted data if possible.

::\***Data Shredding Option**::

::::\***Replicated data(AFR/Erasure)**:: Before deleting read-only files do data shredding, so that the contents are not recoverable. Options on algorithms can be provided.

::::\***Encrypted Data**:: Normal Delete will follow key shredding. This will optimize the data shredding.

**WORM based Data Tiering**

![Overview of WORM Volume Tiering](WORM-Tiering2.png "Overview of WORM Volume Tiering")

::\***WORM Volume pairs for File-Tiering**

::::\***Active Volume Tier** ::

::::::\*Active IO (Read and Write)

::::::\*Faster but Expensive Storage Media (SSD or Faster RPM Disks)

::::::\*Directly connected to the IO Clients

::::\***Passive(Archive) Volume Tier**

::::::\*Passive(Only Read accessed) IO

::::::\*Slower but Cheaper Storage Media

::::::\*Not Connected to Clients

::::\*Both the Active and Passive volume tier can belong to two different clusters or the same cluster

::\***File Stubbing on Retention Transition** :: On Retention Transition (Manual or Auto-commit) data will be purged from the Active Volume Tier and moved to Passive Volume Tier, just leaving behind a file-stub. The Data will be Read-only and adhere to the Retention Policy.

::\***Local Distribute/Replication/Cache Policies**:: Active/Passive Volume tiers will have their own suitable DHT, AFR, Unify, NSR, Cache etc policies/setting

::\***Shared Retention Profile** :: Both the Active and Passive Volume Tier will share common retention profile

::\*'''Data Validation on Passive Volume Tier

::::\*Data Validation Scans

::::\*Detection and Correction

::::\*Data Validation Store

::\***Re-Hydration of Stub** :: The Stub will be Re-Hydrated i.e Data will be moved to Active Volume Tier, on frequent access of data, bases on configurable policies. Just a read-only copy on the Active Volume Tier

![](WORM-Tier-Life.png "WORM-Tier-Life.png")

::\***Advantages of Cross-Volume Based Tiering**

::::\***Network Segregation** :: Archive Tier segregation from the client network. Secured and restricted access.

::::\***Client Abstraction** :: Active client graph not effected when more storage(bricks) are added to the Archive/Passive Volume Tier. Only the Active Volume Tier will be updated. Hence providing abstraction to the client from the Passive/Archival volume.

::::\***Data Maintenance Off-loading** :: Data maintenance such as Data Validation, Data Validation Store, Data shredding will be part of the Passive/Archival Volume.

::::\***Local Distrubute/Replica/Cache Policies**:: Active/Passive Volume tiers will have their own suitable DHT, AFR, Unify, NSR, Cache etc policies/setting. So there is not effect on the Rebalancer/Self-Heal implementations. The stub is yet another file for the rebalancer, in the active volume tier, same as the data(actual file) in the passive volume tier. Hence ease of implementation and no changes to the rebalancer and self-heal.

::::\***Server based tiering**:: The WORM Volume Tiering involves gluster servers and no part of the client is involved. The Decision of tiering and the maintenance of tiered data is prerogative of Active and Passive Volume servers.

::::\***Cold Storage Segregation**:: Cold Storage (Backup and Archival ISV) can be attached to the Passive Volume tier with out interacting with the active cluster.

Owners
------

Joseph Fernandes <josferna@redhat.com>

Current status
--------------

Proposal phase

Benefit to GlusterFS
--------------------

-   Glusterfs will have more realistic Compliance & Archival solution
-   Glusterfs will have dept in HSM (Hierarchical Storage Management)

Scope
-----

### Nature of proposed change

**DISCLAIMER:** The components/approaches discussed give a overview of the solution, as the feature is in the high-level design phase. Reviews/feedback a really welcomed!

***Archive Translator*** : A new translator will be introduced on the server side. These will be the things that the new translator will do w.r.t the

:::\*Active Volume Cluster :

:::::\*WORM/Retention check: Check if the file is read-only (WORM), if so deny any write FOP with ROFS error. Even path modification of the read-only file will not be allowed as, The path of the WORM file is Part of the metadata. So a change of PATH will not be allowed.

:::::\*WORM/Retention Transition:

:::::::\*Manual Transition: Whenever a posix chmod is issued on a normal file, the file will transition into a WORM/Retained file adhering to the Retention Policy it belongs to. This in turn will trigger the migration of the file from the Active Volume to the passive volume.

:::::::\*Automatic Transition:

:::::::::\*NORMAL to WORM/RETAIN: During FOP check If a NORMAL file has expired its Autocommit period, specified by retention policy the file belongs to, then Trigger WORM/Retention Transition , which in turn triggers a Migration to Passive Volume. Return a ROFS to the Client if its a write FOP.

:::::::::\*RETAIN to WORM : During FOP check if a RETAINed file/STUB has expired its retention period. If so change the WORM metadata i.e retention\_period = 0. Pass this FOP to the Passive Volume to have the same effect there.

  
  
NOTE:

  
  
1) The file will be marked for migration. The actual migration is done in background. Once the migration is complete replace the file with a STUB

2) The WORM/Retention metadata will be saved with the file.

:::::\*Redirects FOPS to the Passive Volume : Redirect READ and Delete(if the retention is expired) to the passive volume. For a delete FOP (if the retention is expired) delete the stub.

:::::\*Bypass Rebalancer and Self heal FOPS : Context Flags with the FOP Should be passed by rebalancer/self heal demons, so that such FOPS can be identified. The Rebalancer/Self heal will happen for the Stub also.

:::::\*If a WORM Migrated file is accessed multiple times then trigger the re-hydration of the stub (optional and configurable)

:::\*Passive Volume Cluster :

:::::\*WORM/Retention check:Safe guards the write path. Same as active.

:::::\*Checksum generation Trigger: When a file migrates to the Passive Volume TRIGGER a Checksum generation, if Checksum is the Data Validation(bitrot protection) mechanism. The generation of the checksum is a background process and not the responsibility of the Archive translator.

:::::\* Bypass Rebalancer and Self heal FOPS : Context Flags with the FOP Should be passed by rebalancer/self heal demons, so that such FOPS can be identified.

:::::\*Automatic Transition:

:::::::::\*RETAIN to WORM : During FOP check if a RETAINed file has expired its retention period. If so change the WORM metadata i.e retention\_period = 0.

:::::\*Data Shredding Trigger: if a delete FOP comes for a WORM file (deletable file) then mark it for Data Shredding. Once the file is marked for deletion the it will not be available for Lookup.

***Active-Passive Migrator*** :

  
  
This component resides on the Active Volume.

1. Migrates WORM file from Active to Passive, when trigger by the Archive Translator.

2. For a File to be migrated, n/2 +1 the replicas in the Active volume should be in sync. This is to make sure that the data that is been migrated is correct.

3. The Success of migration happens when the the Data in the Passive Volume matches that of the Active. This can be done via checksum exchange verfication

4. Once the Migration is marked successful the Stubs for the files are created in the Active volume.

5.Is also responsible for rehydration of the STUB, when triggered by the Archive Translator.

*'*Data Validation Scanner *'* :

  
  
This component resides on the Passive Volume.

1. Walks through the namespace (parallel through the bricks) and does data scrubbing i,e generates checksums of the data and compares with the checksum store or uses erasure-coding way to detect anomalies.

2. If there is a mis-match/anomalies report, then tries to repair it with the replica or via the parity.

3. Optimization on walk-through of the namespace can be thought of, Since the PATH of each file is fixed.

***Checksum Store***:

  
  
1. Should be Self validating i.e should detect bit rot in checksums if any.

2. Should not be a DataBase service .

3. Should have a fast search abilities just like a hash-table

***Data Shredder Scan***:

  
  
This component resides on the Passive Volume.

1. Walks through the namespace (parallely through the bricks) and marks files to be deleted/ shredded

2. Once the file is marked for deletion/shredding the file is not accessible for a normal lookup

***Data Shredder***:

  
  
This component resides on the Passive Volume.

1. Picks up the List populated by the Data shredder and does the cleaning accordingly

2. If Data Shredding is set : Shreds the Data and Replicas (Local)

3. Unlinks the File and replica file and clear the checksum entries in the checksum store

  
4. For a Geo Replicated file: If the data shredding is set in the target cluster then the delete action may trigger shredding on the target.

### Implications on manageability

<Glusterd, GlusterCLI, Web Console, REST API>

TBD

### Implications on presentation layer

<NFS/SAMBA/UFO/FUSE/libglusterfsclient Integration>

TBD

### Implications on persistence layer

<LVM, XFS, RHEL ...>

TBD

### Implications on 'GlusterFS' backend

None that we can see

### Modification to GlusterFS metadata

<extended attributes used, internal hidden files to keep the metadata...>

TBD As the design gets into detail

### Implications on 'glusterd'

<persistent store, configuration changes, brick-op...>

TBD As the design gets in detail.

How To Test
-----------

<Description on Testing the feature>

TBD As the design gets in detail.

User Experience
---------------

<Changes in CLI, effect on User experience...>

TBD As the design gets in detail.

Dependencies
------------

<Dependencies, if any>

Documentation
-------------

<Documentation for the feature>

TBD

Status
------

TBD

Comments and Discussion
-----------------------

<Follow here>
