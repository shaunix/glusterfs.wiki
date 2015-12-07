Feature
-------

This feature requests ability to support GlusterFS geo replication at file granularity

Summary
-------

Currently we only support geo-rep at volume level, which doesn't fit the openstack usecase, hence the request for file granularity support

Owners
------

Deepak C Shetty

Current status
--------------

Feature proposed

Usecase
-------

Volumes in openstack cinder map to files in gluster. Hence we need gluster geo-rep at file granularity to support Cinder volume replication and consistency group (CG) usecase.

Detailed Description
--------------------

Volume replication is gaining traction in Cinder community with IBM leading the implementation. Cinder also has plans to introduce Consistency Groups (CG) and allow replication across a CG (needs more study here). At a coarse level this maps to having ability in gluster to provide geo-rep for a file or set of files. Today we have geo-rep at volume granularity only, which doesn't help fit the semantics of openstack Cinder usecase.

Benefit to GlusterFS
--------------------

Better fitment into openstack usecase.

Scope
-----

Geo-rep

### Nature of proposed change

New feature

### Implications on manageability

None

### Implications on presentation layer

Ability to support geo-rep at file(s) granularity

### Implications on persistence layer

### Implications on 'GlusterFS' backend

### Modification to GlusterFS metadata

### Implications on 'glusterd'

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
