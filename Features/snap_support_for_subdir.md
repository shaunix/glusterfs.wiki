Feature
-------

This feature provides a way for providing GlusterFS snapshot at subdir granularity (applicable for all protocols)

Summary
-------

This features provides a way to support GlusterFS snapshot at subdir granularity where a subdir could be exported as a share, hence the need for supporting snaps at subdir granularity.

Owners
------

Deepak C Shetty

Current status
--------------

Feature proposed

Usecase
-------

In openstack Manila, we support single and multi-tenant GlusterFS drivers where we map 1 Manila share = 1 Glusterfs subdir and Manila supports APIs for taking share snaps, create a new share using snap etc

Detailed Description
--------------------

In openstack, GlusterFS volume fits as a container and files/dir in GlusterFS are mapped to openstack cinder volumes / manila shares respectively. Today we support 1 Manila share = 1 GlusterFS subdir, but with this approach we cannot support Manila snapshot API as we don't yet support snapshot at subdir level in GlusterFS, hence the need for this feature.

Benefit to GlusterFS
--------------------

Better utilisation of GlusterFS and better fitment into openstack usecase.

Scope
-----

Applicable for all protocols (glusterfs, nfs, cifs)

### Nature of proposed change

New feature

### Implications on manageability

I believe new CLIs will need to be introduced to support taking snaps at subdir level?

### Implications on presentation layer

User can take snaps at subdir level

### Implications on persistence layer

### Implications on 'GlusterFS' backend

### Modification to GlusterFS metadata

### Implications on 'glusterd'

How To Test
-----------

Create subdirs in GlusterFS volume and take snapshot of them.

User Experience
---------------

More granular control for snapshots.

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
