Feature
-------

This feature requests ability to support data shredding in GlusterFS

Summary
-------

From a cloud usecase perspective, it would be good to support data shredding feature which shreds the data on the bricks as part of volume delete operation.

Owners
------

Deepak C Shetty

Current status
--------------

Feature proposed

Usecase
-------

Openstack Manila share maps to Gluster volume or subdir depending on the protocol being used. As part of Manila share delete operation, it would be desirable to have the data on the bricks removed (shredded) permanently such that it won't be recoverable by any means. Once thats done, the gluster volume or subdir can be deleted and re-used in future.

Detailed Description
--------------------

Currently when we want to re-use a gluster volume and/or subdir across create/delete/create cycle of openstack Manila, we do a \`rm -fr\` operation which is good enuf from a tenant's perspective (because tenant don't have access to underlying bricks) but it will be more secure and desirable to provide ability to shred the data (write zeroes, random data and/or use any other sophisticated shredding algo.) as part of volume delete, which can be optional and can be exploited if available in GlusterFS based on the cloud usecase. For eg: It can help provide differentiated services in a cloud based usecase/model.

It can be enviosined as a new translator with plugin functionality where the plugin decides the type of shredding to be performed.

Benefit to GlusterFS
--------------------

Better fitment into openstack usecase, especially in the differentiated services usecase!

Scope
-----

Gluster core

### Nature of proposed change

New feature

### Implications on manageability

New cli option as part of volume delete to optionally shred data too

### Implications on presentation layer

Ability to support data shredding as a data security feature

### Implications on persistence layer

### Implications on 'GlusterFS' backend

### Modification to GlusterFS metadata

### Implications on 'glusterd'

How To Test
-----------

Use the CLI volume delete option and/or REST APIs as applicable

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
