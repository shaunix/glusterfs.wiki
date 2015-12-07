Feature
-------

This feature requests ability to dump the GlusterFS volume's usable size in the gluster volume info command output

Summary
-------

While working with a set of GlusterFS volumes, there is no way for consumer to pick the right volume based on the size (given there is a need to pick based on size) as the size info is un-available in any of the cli output

Owners
------

Deepak C Shetty

Current status
--------------

Feature proposed

Usecase
-------

In openstack we use GlusterFS as a backend for Manila (File Share as a Service) and Manila is fed with the list of pre-created GlusterFS volumes from which it needs to pick one to satisfy the incoming create\_share request. It cannot pick the optimum volume unless it knows the size of each of the GlusterFS volume.

Detailed Description
--------------------

There is no way for Manila to pick the right gluster volume for a given req, unless we mount each volume, do \`df -h\` get the size , create a list / DB of all the info and then use that info to figure whats the right volume to pick for a given size req. I think it would help if \`gluster volume info\` also provided a peek into the usable size of the volume, which can help mgmt applns incl. openstack a lot in deciding which to pick for the incoming req. It will act as a weight factor in selecting the gluster volume based on size.

Benefit to GlusterFS
--------------------

Better fitment into openstack usecase

Scope
-----

glusterd cli

### Nature of proposed change

New feature

### Implications on manageability

Enhance existing cli (gluster volume info)

### Implications on presentation layer

Ability to know the usable size of the gluster volume

### Implications on persistence layer

### Implications on 'GlusterFS' backend

### Modification to GlusterFS metadata

### Implications on 'glusterd'

How To Test
-----------

Using the CLI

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
