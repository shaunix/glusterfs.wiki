Feature
-------

This feature requests ability to create new share (gluster volume or subdir) from snapshot

Summary
-------

Provide ability to create a new share (gluster volume or subdir depending on how gluster volume is exposed to end user) from a existing snapshot

Owners
------

Deepak C Shetty

Current status
--------------

Feature proposed

Usecase
-------

Openstack Manila has semantics of creating a new share (from scratch or from snapshot) and hence this feature request.

Detailed Description
--------------------

NOTE: 'share' here would mean a gluster volume or a subdir inside a volume (depending on what is used to export a share as seen by openstack user).

Openstack in general has a concept of creating snapshot and then creating a new entity (cinder volume, manila share, or a new VM) from the snapshot. In order to fit those semantics, gluster needs to provide support for creating snaps (which is only at volume level today, not at subdir level) and ability to create new share (new gluster volume or new subdir based on the mapping in openstack) from an existing snapshot.

In general too, snaps are created to be used as golden images/shares which are then used to create new images/shares to give out to different user/tenants for them to use.

Benefit to GlusterFS
--------------------

Better fitment into openstack usecase.

Scope
-----

gluster snapshot improvement

### Nature of proposed change

New feature

### Implications on manageability

None

### Implications on presentation layer

User has ability to create new share from snapshot

### Implications on persistence layer

### Implications on 'GlusterFS' backend

### Modification to GlusterFS metadata

### Implications on 'glusterd'

New cli to create a gluster volume from snapshot

How To Test
-----------

Use the CLI volume set option and/or REST APIs as applicable

User Experience
---------------

See \`Implications on presentation layer\` above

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
