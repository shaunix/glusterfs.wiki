Feature
-------

This feature provides a way to enable SSL authentication at GlusterFS subdir granularity. Applicable for native glusterfs protocol only.

Summary
-------

Currently SSL auth is at the GlusterFS volume granularity and this feature will help extend it to the subdir granularity.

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

This will help support 1 subdir = 1 share in openstack Manila which is desirable as it fits into the workflow of openstack nicely.

Detailed Description
--------------------

GlusterFS today fits as a container in openstack Cinder and each new cinder volume maps to a file in GlusterFS, so extending the same analogy to Manila is desirable and logical too. User provides a GlusterFS volume to openstack Manila as a container and each new Manila share can be mapped to a new subdir inside GlusterFS volume and we would want the share to be accessed by openstack tenants using secure SSL based auth, hence the need for this feature.

This would mean that we would need to provide SSL keys and certs for each subdir that we want to be accessed from the client side. Currently the path for SSL keys and certs is hardcoded and applicable for the entire GlusterFS volume.

Scope
-----

Applicable to GlusterFS native protocol (glusterfs) only

### Nature of proposed change

Extends existing feature

### Implications on manageability

auth.ssl-allow might need to be extended and/or modified to support subdir level access control. Maybe add another option to disable GlusterFS volume level support (meaning clients shouldn't be able to mount the whole volume ever)

### Implications on presentation layer

Instead of \`mount -t glusterfs server:/volname /mnt\` clients need to use \`mount -t glusterfs server:/volname/subdir /mnt\`

### Implications on persistence layer

Move the certs and keys path from /etc/ssl to some other place where certs and keys can be managed for each subdir that we want to export to the client. There should be a good way to map the subdir to the path where its certs/keys are kept for ease of reference, usability and debuggability.

### Implications on 'GlusterFS' backend

### Modification to GlusterFS metadata

### Implications on 'glusterd'

How To Test
-----------

Enhance the existing SSL auth based tests to cover subdir granularity.

User Experience
---------------

User can use this feature to better utilise his/her GlusterFS deployment as it provide more granular control.

Dependencies
------------

Documentation
-------------

---

Status
------

Comments and Discussion
-----------------------

---
