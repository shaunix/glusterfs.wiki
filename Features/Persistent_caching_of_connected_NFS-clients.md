Feature
-------

Persistent caching of connected NFS-clients

Summary
-------

NFSv3 depends on the MOUNT protocol. When an NFS-client mounts an export, the MOUNT protocol is used to get the initial file-handle. With this handle, the NFS-service can be contacted. The actual services providing the MOUNT and NFSv3 protocol can be separate (Linux kernel NFSd) or implemented closely together (Gluster NFS-server).

Now, when the Linux kernel NFS-server is used, the NFS-clients are saved my the rpc.mountd process (which handles the MOUNT protocol) in `/var/lib/nfs/rwtab`. This file is modified on mounting and unmounting. This feature is about providing a persistent cache similar to this, but for the GlusterFS NFS-server.

Owners
------

Niels de Vos <ndevos@redhat.com>

Current status
--------------

100% implemented. Needs user documentation.

Detailed Description
--------------------

<Detailed Feature Description>

Benefit to GlusterFS
--------------------

<Describe Value additions to GlusterFS>

Scope
-----

### Nature of proposed change

Currently all Storage Servers acting as NFS-servers maintain their own in-memory list of connected NFS-clients. A restart of `glusterfs/nfs` will empty the list.

### Implications on manageability

Listing the connected NFS-clients (with `showmount`) becomes more accurate.

### Implications on presentation layer

NFS: nfs-utils 'showmount' tool becomes more usable.

### Implications on persistence layer

None

### Implications on 'GlusterFS' backend

None

### Modification to GlusterFS metadata

None

### Implications on 'glusterd'

A new file (`/var/lib/glusterd/nfs/rmtab`) that contains the connected NFS-clients.

How To Test
-----------

<Description on Testing the feature>

User Experience
---------------

<Changes in CLI, effect on User experience...>

Dependencies
------------

<Dependencies, if any>

Documentation
-------------

<Documentation for the feature>

Status
------

<Status of development - Design Ready, In development, Completed>

Comments and Discussion
-----------------------

[Gluster-devel: What functionality is expected from persistent NFS-client tracking?](http://lists.nongnu.org/archive/html/gluster-devel/2013-01/msg00093.html)
