Feature
-------

This feature requests ability to support gluster quota with SSL based authentication

Summary
-------

Currently it seems enabling glusterfs quota with SSL based auth is broken. See <http://supercolony.gluster.org/pipermail/gluster-devel/2014-September/042317.html> for more details

Owners
------

Deepak C Shetty

Current status
--------------

Feature proposed

Usecase
-------

Openstack Manila uses glusterfs native protocol with SSL based auth to provide secure and multi-tenant access to glusterfs volumes as Manila shares. It uses quota to restrict the volume size to the Manila share size given by user/admin. Currently its broken. See link above

Detailed Description
--------------------

As part of Manila create share workflow, we need to create a new gluster volume and use quota to set the size of the volume inline with the size passed by Manila user/admin. Currently it looks like quota does an internal mount which fails when gluster volume is enabled for SSL based auth.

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

User should be able to use quota with SSL based auth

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
