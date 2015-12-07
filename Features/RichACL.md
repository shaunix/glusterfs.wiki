Feature
-------

RichACL Support in GlusterFS

Summary
-------

GlusterFS supports POSIX ACL. GlusterFS volume is accessible via multiple access protocols e.g. Fuse, NFSv3, NFSv4 (NFS-Ganesha), SMB, etc. All of which use different ACLs. To provide multi-protocol access GluterFS should support a compatible and more richer ACLs. And hence RichACL.

-

Owners
------

Rajesh Joseph <rjoseph@redhat.com>

Current status
--------------

Gluster implementation yet to start.

Andreas Gruenbacher provided RichACL support in Ext4 and also provided librichacl. Niels De Vos created a Fedora repo for the RichACL supported kernel, tools and library.

<https://copr.fedoraproject.org/coprs/devos/richacl/>

Related Feature Requests and Bugs
---------------------------------

Detailed Description
--------------------

Richacls are an implementation of NFSv4 ACLs which has been extended by file masks to better fit the standard POSIX file permission model. The main goal is to provide a consistent file permission model locally as well as over various remote file system protocols like NFSv4 and CIFS; this is expected to significantly improve interoperability in mixed operating system environments, both when Linux is used as a client and as a server.

Richacls share some design elements with POSIX ACLs, but they go beyond POSIX ACLs in several ways. Converting from POSIX ACLs to richacls is relatively easy, but converting back from richacls to POSIX ACLs is not possible without losing information.

Planning to provide a new xlator which can provide support for richacl. RichACL support can be provided in the protocol layer, but for true multi-protocol support RichACL implementation must be present in GlusterFS.

RichACLs are stored as Extended Attributes (EA) in the file-system. If the lower file-system can support RichACL then RichACLs can be directly stored as "system.richacl" else it needs to be stored with a different name.

Benefit to GlusterFS
--------------------

Needed for multi-protocol support. Users can get more granular ACL support.

Scope
-----

### Nature of proposed change

New RichACL translator.

### Modification to GlusterFS metadata

New extended attributes will be used

How To Test
-----------

Dependencies
------------

Documentation
-------------

Status
------

Comments and Discussion
-----------------------
