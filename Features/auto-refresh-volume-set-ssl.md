Feature
-------

This feature requests ability to auto refresh the volume (volfile) after volume set'ing SSL options

Summary
-------

Provide ability to auto refresh \`volume set\` options for SSL auth. Options are client.ssl, server.ssl and auth.ssl-allow

Owners
------

Deepak C Shetty

Current status
--------------

Feature proposed

Usecase
-------

Openstack Manila uses glusterfs native protocol with SSL based auth to provide secure and multi-tenant access to glusterfs volumes as Manila shares. Currently we need to restart the gluster volume after setting the ssl options which isn't elegant and in many cases may break the user using the gluster volume as a share.

Detailed Description
--------------------

As part of manila allow/deny access we set/reset auth.ssl-allow volume option. This doesn't take effect until we restart gluster volume. We also enable client.ssl and server.ssl when we take over a gluster volume as a share in Manila, these options also aren't takign effect unless we restart gluster volume. We need a way to autorefresh these options without needign a restart.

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

User doesn't need to do a volume restart post setting/resetting of any SSL auth option.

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
