Feature
-------

Put user data on a different storage medium than meta-data.

Summary
-------

SSDs may be too costly to replace spinning disks with. Buying a single small SSD that captures frequently touched meta data has been shown to deliver significant performance in some cases. For small file IO, the number of disks seeks can be reduced as the ratio of meta-data to data is high.

Owners
------

Dan Lambright <dlambrig@redhat.com>

Current status
--------------

A prototype is on the forge.

Detailed description
--------------------

The feature allows a second path to be given when a volume is created. The second path will be where meta data is stored. Meta-data includes directory structures, extended attributes, and change logs.

A soft link shall exist between the two sub-volumes. The link will replace the GFID file's link.

If either the SSD or spinning disk fails, the entire volume is considered unusable.

Future versions of this will abstract the interface to the user data such that it may be stored on something other than a file system, i.e. a data base or object based storage.

Benefits to glusterfs
---------------------

Scope
-----

### Nature of proposed change

All changes are made to the posix translator.

### Implications on manageability

A percent character % separates the metadata volume from the data volume. In the example below, /home/datahome is mounted on a spinning disk and /brick/v3 is mounted over an SSD.

gluster volume create v3 "10.16.154.249:/brick/v3%/home/datahome"

### Implications on presentation layer

### Implications on persistence layer

### Implications on 'GlusterFS' backend

### Modification to GlusterFS metadata

### Implications on 'glusterd'

How to test
-----------

User experience
---------------

Dependencies
------------

Documentation
-------------

Status
------

Comments and discussion
-----------------------
