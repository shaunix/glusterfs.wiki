Feature
-------

This feature requests ability to provide capabilities support in GlusterFS

Summary
-------

There is no way today for client or consumer of GlusterFS to determine if it supports snapshots or not. The only way I know is to attempt snapshot create and if it fails we assume it was not supported.

Owners
------

Deepak C Shetty

Current status
--------------

Feature proposed

Usecase
-------

In openstack we use GlusterFS as a backend for Manila (File Share as a Service) and Manila supports taking snapshots which translate to GlusterFS snapshots. Manila as part of its configuration is provided with a list of GlusterFS volumes to work with and there is no way for Manila to query/know whether the GlusterFS volumes support snapshot or not. Recall that we support snapshots only when brick are backed by LV, otherwise we don't.

Detailed Description
--------------------

Hence it makes perfect sense to have a capabilities CLI or provide this info in some other cli (volume info ? ) where the consumer of GlusterFS volumes can determine whether snapshot is supported or not and accordingly handles its request (Eg; Manila can say "Not Implemented" if snap isn't supported)

Benefit to GlusterFS
--------------------

Better fitment into openstack usecase

Scope
-----

glusterd cli

### Nature of proposed change

New feature

### Implications on manageability

New cli option or enhance existing cli

### Implications on presentation layer

Ability to detect gluster volume capabilities

### Implications on persistence layer

### Implications on 'GlusterFS' backend

### Modification to GlusterFS metadata

### Implications on 'glusterd'

How To Test
-----------

Use the CLI to determine the capabilities of glusterfs esp. snapshot support!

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
