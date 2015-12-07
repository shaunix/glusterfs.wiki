Feature
-------

This feature provides a way for creating (carving) glusterfs volumes on the fly given the trusted storage pool

Summary
-------

Provide ability in glusterd (hence gluster cli) to create a volume by specifying the size needed for the volume and glusterd should choose the right set of brick(s) from a pre-configured pool of host(s) and create the volume of that size.

Owners
------

Deepak C Shetty

Vijay Bellur

Current status
--------------

Feature proposed

Usecase
-------

Openstack storage uses something called pool based storage management, where in a storage pool is managed by openstack and volume/share/objects are created within the pool by openstack services in response to user/admin actions. Openstack Manila is no different & Manila's api to create a share conforms well to pool based management approach. For eg: Manila's create new share (with backend specific QoS options) of a particular size can be mapped to gluster if it supports the ability to create volumes on the fly of a specific size and is able to honor the QoS options too, hence this feature request.

Detailed Description
--------------------

Glusterd has the advantage of being completely aware of the cluster since it is a distributed service and hence can play a role in identifying the right set of bricks that can form a volume conforming to certain requirements.

Example of requirements could be:

- Create a distributed volume of size 100TB

- Create a replicated volume of size 200TB using SSDs only

etc.

The primary disadvantage in having a standalone agent implement this functionality is that it would not be cluster aware. Building knowledge of it or using glusterd APIs to derive this information can be error prone.

Having this feature also helps in keeping the isolation between virtualization admin (who consumes the storage) and Storage admin (who provisions the storage) and hence it fits into the productions/field usecase very aptly.

Benefit to GlusterFS
--------------------

Better utilisation of GlusterFS and better fitment into openstack usecase.

Scope
-----

Applicable for all protocols (glusterfs, nfs, cifs)

### Nature of proposed change

New feature

### Implications on manageability

New cli and maybe REST API too (if REST APIs features make into 3.7)

### Implications on presentation layer

User can create volumes without worrying about bricks/hosts topology and of the specific size needed. This could act as 1-step volume creation Vs the existing multi-step (create volume, enable quota, set other options etc)

### Implications on persistence layer

### Implications on 'GlusterFS' backend

### Modification to GlusterFS metadata

### Implications on 'glusterd'

Awareness of bricks, its capabilities will be needed in glusterd

How To Test
-----------

Use the CLI and/or REST APIs as applicable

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
