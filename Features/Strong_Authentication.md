([Back to the Features page](Features "wikilink"))

Feature
-------

Strong Authentication

Summary
-------

Strong authentication via GSSAPI or other Kerberos method would provide the ability to run Gluster as a Linux native distributed filesystem for home and project folders in environments that require strong authentication.

Other examples of this security functionality exist in OpenAFS and NFSv4 w/ Kerberos.

Owners
------

<Feature Owners - Ideally includes you :-)> [Niels de Vos](User:Ndevos "wikilink")

Current status
--------------

In planning/research.

Detailed Description
--------------------

<Detailed Feature Description>

Benefit to GlusterFS
--------------------

Increased adoption and use cases. Some environments cannot consider any shared filesystem that can't do strong authentication.

Scope
-----

### Nature of proposed change

Likely extensive coding work to integrate GSSAPI.

### Implications on manageability

Additional optional complexity for optional security level.

### Implications on presentation layer

<NFS/SAMBA/UFO/FUSE/libglusterfsclient Integration>

-   Possible enhancements to allow GSSAPI NFS or CIFS exports.

### Implications on persistence layer

<LVM, XFS, RHEL ...>

### Implications on 'GlusterFS' backend

<brick's data format, layout changes>

### Modification to GlusterFS metadata

<extended attributes used, internal hidden files to keep the metadata...>

### Implications on 'glusterd'

<persistent store, configuration changes, brick-op...>

How To Test
-----------

<Description on Testing the feature>

User Experience
---------------

This change would hopefully facilitate an NFSv4-like experience for users where we could use GSSAPI to bring strong authentication to homes and project folders served on Gluster. A proven production example of this functionality that exists today on Linux systems would be OpenAFS.

Dependencies
------------

-   A KDC of some sort. (MS AD, or Kerberos KDC)
-   Various Samba packages common to the baseline.

Documentation
-------------

Administrators should be able to leverage existing GSSAPI configurations to pass tickets to Gluster.

Status
------

In planning/research.

Comments and Discussion
-----------------------

<Follow here>
