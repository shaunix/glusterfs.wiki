GlusterFS 3.7 Release Planning
------------------------------

Tentative Dates:

9th Mar, 2015 - Feature freeze & Branching

28th Apr, 2015 - 3.7.0 Beta Release

14th May, 2015 - 3.7.0 GA

Features in GlusterFS 3.7
-------------------------

\*;[Features/Feature\_Smallfile\_Perf](Features/Feature_Smallfile_Perf "wikilink"): Small-file performance enhancement - multi-threaded epoll implemented.

\*;[Features/data-classification](Features/data-classification "wikilink"): Tiering, rack-aware placement, and more. - Policy based tiering implemented

\*;[Features/Trash](Features/Trash "wikilink"): Trash translator for GlusterFS

\*;[Features/Object\_Count](Features/Object_Count "wikilink")

\*;[Features/SELinux\_Integration](Features/SELinux_Integration "wikilink")

\*;[Features/Exports\_Netgroups\_Authentication](Features/Exports_Netgroups_Authentication "wikilink")

\*;[Features/pbspbr](Features/pbspbr "wikilink"): Policy Based Split-brain resolution

\*;[Features/BitRot](Features/BitRot "wikilink")

\*;[Features/Gnotify](Features/Gnotify "wikilink")

\*;[Features/improve\_rebalance\_performance](Features/improve_rebalance_performance "wikilink")

\*;[Features/Upcall-infrastructure](Features/Upcall-infrastructure "wikilink"): Support for delegations/lease-locks, inode-invalidation, etc..

\*;[Features/Gluster CLI for ganesha](Features/Gluster_CLI_for_ganesha "wikilink"): Gluster CLI support to manage nfs-ganesha exports

\*;[Features/Scheduling of Snapshot](Features/Scheduling_of_Snapshot "wikilink"): Schedule creation of gluster volume snapshots from command line, using cron.

\*;[Features/sharding-xlator](Features/sharding-xlator "wikilink")

\*;[Features/HA\_for\_ganesha](Features/HA_for_ganesha "wikilink"): HA support for NFS-Ganesha

\*;[Features/Clone of Snapshot](Features/Clone_of_Snapshot "wikilink")

Other big changes
-----------------

\*; [GlusterD Daemon code refactoring](GlusterD_Daemon_code_refactoring "wikilink"): GlusterD manages a lot of other daemons (bricks, NFS server, SHD, rebalance etc.), and there are several more on the way. This refactoring will introduce a common framework to manage all these daemons, which will make maintainance easier.

\*; [RCU in GlusterD](RCU_in_GlusterD "wikilink"): GlusterD has issues with thread synchronization and data access. This has been discussed on <http://www.gluster.org/pipermail/gluster-devel/2014-December/043382.html> . We will be using the RCU method to solve these issues and will be using [Userspace-RCU](http://urcu.so) to help with the implementation.

Features beyond GlusterFS 3.7
-----------------------------

\*;[Features/Easy addition of custom translators](Features/Easy_addition_of_custom_translators "wikilink")

\*;[Features/outcast](Features/outcast "wikilink"): Outcast

\*;[Features/rest-api](Features/rest-api "wikilink"): REST API for Gluster Volume and Peer Management

\*;[Features/Archipelago\_Integration](Features/Archipelago_Integration "wikilink"): Improvements for integration with Archipelago

Release Criterion
-----------------

-   All new features to be documented in admin guide

<!-- -->

-   Regression tests added

