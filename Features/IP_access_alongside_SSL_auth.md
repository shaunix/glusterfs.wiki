Feature
-------

This feature provides a way to apply IP based access control alongside SSL based auth (for glusterfs native protocol only)

Summary
-------

This feature proposed to provide a way to apply both IP based access control and SSL based auth at the same time.

NOTE: If subdir based SSL auth feature (http://www.gluster.org/community/documentation/index.php/Features/Subdir\_support\_in\_SSL\_auth) is supported, then this feature extends to that as well!

Owners
------

Deepak C Shetty

Jeff Darcy

Vijay Bellur

Current status
--------------

Feature proposed

Usecase
-------

In openstack Manila, for the scenario where instances (invoked from a pre-built golden image w/ SSL certs pre-installed) of the same tenant are configured to access the GlusterFS share using SSL based auth, we would want to further restrict some of the instances using their IP address.

Detailed Description
--------------------

Per the discussion with Jeff Darcy, today we can either enable IP based auth or SSL based auth (logical OR) but not both at the same time. In openstack Manila, we would envision a scenario where it would be desirable to have some instances of a particular tenant access GlusterFS share using SSL auth but other instances (of the same tenant) access a different GlusterFS share using SSL auth. In such a scenario, with SSL certs pre-loaded, this can't be achieved unless we further restrict the GlusterFS share access using IP of the instances.

In other words, we need to to be able to provide IP based access and SSL based access both applied at the same time (logical AND)

Benefit to GlusterFS
--------------------

Helps it fit in openstack usecase

Scope
-----

Applicable to GlusterFS native protocol (glusterfs) only

### Nature of proposed change

Extends existing feature

### Implications on manageability

A new gluster volume set option (maybe auth.ssl-allow-ips) need to be added

### Implications on presentation layer

None

### Implications on persistence layer

None

### Implications on 'GlusterFS' backend

RPC layer needs to support the \`logical AND\` of IP and SSL based auth at the same time.

### Modification to GlusterFS metadata

None

### Implications on 'glusterd'

None

How To Test
-----------

Create 2 clients, enabled to access the GlusterFS share usign SSL auth, but further restricted using IP based auth. The client whose IP is allowed in the volume options should be able to mount using SSL auth and the other client whose IP isn't allowed shouldn't be able to mount, inspite of the client having the right SSL client certs.

User Experience
---------------

No change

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
