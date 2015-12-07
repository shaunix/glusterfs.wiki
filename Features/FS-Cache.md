# FS-Cache

When you are interested in working on this feature, please copy the contents of the [Feature Template](Features/Feature_Template "wikilink") into this page and complete the text.

### Proposal Summary

The Linux kernel offers the FS-Cache subsystem for client side on-disk caching of network filesystems. This functionality has been hooked into NFS, AFS and other filesystems. Gluster could benefit from on-disk caches for repeated-read workloads. Adding support for FS-Cache in the FUSE layer would transparently improve the performance of certain Gluster applications.

Proposed by: [Niels de Vos](User:Ndevos "wikilink") <ndevos@redhat.com>
Developed by: Vimal Kumar <arvimal@yahoo.in>
Related BUG: [883785](https://bugzilla.redhat.com/883785)  

### Upstream Work

Most of the upstream work will need to be done at the [fuse-devel mailinglist](https://lists.sourceforge.net/lists/listinfo/fuse-devel). The modifications to the Linux FUSE kernel module should get posted for upstream review as early as possible, probably it would be good to post an initial design document to fuse-devel, [linux-cachefs](https://www.redhat.com/mailman/listinfo/linux-cachefs) and [gluster-devel](http://supercolony.gluster.org/mailman/listinfo/gluster-devel) too.

### Related Information

-   [FS-Cache in Red Hat Enterprise Linux 7](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html-single/Storage_Administration_Guide/#ch-fscache)
-   NFS with 'fsc' mount option and 'cachefilesd'
-   <http://git.kernel.org/cgit/linux/kernel/git/torvalds/linux.git/tree/Documentation/filesystems/caching/netfs-api.txt>
-   [fuse-devel mailinglist](https://lists.sourceforge.net/lists/listinfo/fuse-devel)
-   [Linux-cachefs mailinglist](https://www.redhat.com/mailman/listinfo/linux-cachefs)

