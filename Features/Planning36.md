GlusterFS 3.6 Release Planning
------------------------------

Tentative Dates:

4th Mar, 2014 - Feature proposal freeze

17th Jul, 2014 - Feature freeze & Branching

12th Sep, 2014 - Community Test Weekend \#1

21st Sep, 2014 - 3.6.0 Beta Release

22nd Sep, 2014 - Community Test Week

31st Oct, 2014 - 3.6.0 GA

Feature proposal for GlusterFS 3.6
----------------------------------

### Features in 3.6.0

-   [Features/better-ssl](Features/better-ssl "wikilink")
     Various improvements to SSL support.

<!-- -->

-   [Features/heterogeneous-bricks](Features/heterogeneous-bricks "wikilink")
     Support different-sized bricks.

<!-- -->

-   [Features/disperse](Features/disperse "wikilink")
     Volumes based on erasure codes.

<!-- -->

-   [Features/glusterd-volume-locks](Features/glusterd-volume-locks "wikilink")
     Volume wide locks for glusterd

<!-- -->

-   [Features/persistent-AFR-changelog-xattributes](Features/persistent-AFR-changelog-xattributes "wikilink")
     Persistent naming scheme for client xlator names and AFR changelog attributes.

<!-- -->

-   [Features/better-logging](Features/better-logging "wikilink")
     Gluster logging enhancements to support message IDs per message

<!-- -->

-   [Features/Better peer identification](Features/Better_peer_identification "wikilink")

<!-- -->

-   [Features/Gluster\_Volume\_Snapshot](Features/Gluster_Volume_Snapshot "wikilink")
-   [Features/Gluster\_User\_Serviceable\_Snapshots](Features/Gluster_User_Serviceable_Snapshots "wikilink")

\*;[Features/afrv2](Features/afrv2 "wikilink"): Afr refactor

-   [Features/RDMA\_Improvements](Features/RDMA_Improvements "wikilink")
     Improvements for RDMA

<!-- -->

-   [Features/Server-side\_Barrier\_feature](Features/Server-side_Barrier_feature "wikilink")
     A supplementary feature for the [Features/Gluster\_Volume\_Snapshot](Features/Gluster_Volume_Snapshot "wikilink") which maintains the consistency across the snapshots.

### Features beyond 3.6.0

-   [Features/Feature\_Smallfile\_Perf](Features/Feature_Smallfile_Perf "wikilink")
     Small-file performance enhancement.

<!-- -->

-   [Features/data-classification](Features/data-classification "wikilink")
     Tiering, rack-aware placement, and more.

<!-- -->

-   [Features/new-style-replication](Features/new-style-replication "wikilink")
     Log-based, chain replication.

<!-- -->

-   [Features/thousand-node-glusterd](Features/thousand-node-glusterd "wikilink")
     Glusterd changes for higher scale.

<!-- -->

-   [Features/Trash](Features/Trash "wikilink")
     Trash translator for GlusterFS

<!-- -->

-   [Features/Object\_Count](Features/Object_Count "wikilink")
-   [Features/SELinux\_Integration](Features/SELinux_Integration "wikilink")
-   [Features/Easy addition of custom translators](Features/Easy_addition_of_custom_translators "wikilink")
-   [Features/Exports\_Netgroups\_Authentication](Features/Exports_Netgroups_Authentication "wikilink")
    [Features/outcast](Features/outcast "wikilink"): Outcast  

\*;[Features/pbspbr](Features/pbspbr "wikilink"): Policy Based Split-brain resolution

-   [Features/rest-api](Features/rest-api "wikilink")
     REST API for Gluster Volume and Peer Management

<!-- -->

-   [Features/Archipelago\_Integration](Features/Archipelago_Integration "wikilink")
     Improvements for integration with Archipelago

Proposing New Features
----------------------

New features should follow the template proposed here:

`* `[`New` `Feature` `Template`](Feature_Template "wikilink")

Use the template to create a new feature page, and then link to it from the "Feature Proposals" section above - or from [Features](Features "wikilink")

Release Criterion
-----------------

-   All new features to be documented in admin guide

<!-- -->

-   Feature tested as part of testing days.

<!-- -->

-   More to follow

