UPDATE
------

Please see the [3.4 Features Page](Features34 "wikilink") for a list of features that will make it into 3.4.

Everything below is solely for historical and archival purposes.

### Beta Releases and Testing

-   [Patches to accept or prune](PatchPruning "wikilink") - this is a running list of patches to accept and merge for 3.4 or wait for 3.5. See [this link](http://www.gluster.org/glusterfs-3-4-planning/) for live updates to the etherpad.

Planning for GlusterFS 3.4
--------------------------

Preliminary list of things we want to implement.

### Core Features

Core means "we really really really want to implement for this cycle."

-   VM image store - see QEMU integration, libglusterfs changes
-   QEMU integration - plugging libglusterfsclient into libvirt
    -   BD translator
    -   See Bharata Rao, Mohan's patch sets
-   Multi-master GeoReplication - Csaba, jdarcy, venky
-   Management UI - (oVirt collaboration) - Shireesh
-   libglusterfsclient API - Avati
-   [Multi-tenancy](Planning34/multi-tenancy "wikilink") with [client\_t](Planning34/client_t "wikilink")
    -   transport encryption, uid-gid mapping (probable)
-   [WORM (write once read many)](Features/worm "wikilink")
-   UFO enhancements - rebasing on latest release
-   HDFS performance enhancements
-   glocate (path info, set location) and gfind (marker)
-   rebalance specific folder
-   Glusterd - expose all volume options
-   [Operating version for glusterd](Features/Opversion "wikilink")
-   All key library functions and translators should have code comments
-   Log messages review

### Nice to Have

Nice to have means "we'd love to implement this for 3.4, but chances are it will be pushed into a later release."

-   HDFS library enhancements
    -   rebase for later releases of Hadoop
    -   buffered writes
-   Encryption (data and auth)
    -   kerberos for auth? SSL for auth & data?
-   Snapshots
-   Filesystem versioning (probably git translator)
-   GeoRep sparse replicas
-   file compression & de-dupe

### Contributed Feature Ideas

-   [Block device translator](Planning34/BD "wikilink") (more info coming soon)
-   [Puppet module to manage Gluster](Planning34/PuppetModule "wikilink")
-   [Inotify Support](Planning34/Inotify "wikilink")
-   [Elastic Brick](Planning34/ElasticBrick "wikilink")
-   [Disperse translator](Planning34/Disperse "wikilink")
-   [Duplicate Request Cache](Features/DRC "wikilink")
-   [Split-network configurations](Features/SplitNetwork "wikilink")
-   [Server Quorum](Features/Server-quorum "wikilink")

Proposing New Features
----------------------

New features should follow the template proposed here:

`* `[`New` `Feature` `Template`](Feature_Template "wikilink")

Use the template to create a new feature page, and then link to it from the "Contributed Features" section above - or from [Features](Features "wikilink")
