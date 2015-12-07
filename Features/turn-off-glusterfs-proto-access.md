Feature
-------

This feature requests ability to turn off 'glusterfs' protocol access to the gluster volume

Summary
-------

Provide ability to turn off/on glusterfs protocol access while leaving other protocols (SMB/NFS) as-is

Owners
------

Deepak C Shetty

Current status
--------------

Feature proposed

Usecase
-------

Openstack Manila has glusterfs drivers for native protocol (glusterfs) and NFS. Since there is no cli/volume-set way of turning off 'glusterfs' protocol, the NFS driver can't use the same. Its desirable to turn off glusterfs protocol for NFS driver as it only allows access to gluster volume via NFS only

Detailed Description
--------------------

Like we have a option to turn off NFS exports, similarly an option is desirable to have to turn off glusterfs protocol so that we can configure gluster volume to be as secure and lean as possible. See usecase above for more details.

Benefit to GlusterFS
--------------------

Better fitment into openstack usecase.

Scope
-----

Applicable for glusterfs protocol

### Nature of proposed change

New feature

### Implications on manageability

None

### Implications on presentation layer

Better configurability of gluster volume. New volume set option maybe.

### Implications on persistence layer

### Implications on 'GlusterFS' backend

### Modification to GlusterFS metadata

### Implications on 'glusterd'

How To Test
-----------

Use the CLI volume set option and/or REST APIs as applicable

User Experience
---------------

Better customization and security of glusterfs volumes.

Dependencies
------------

None

Documentation
-------------

---

Status
------

Comments and Discussion
-----------------------

---
