Feature
=======

Duplicate Request Cache (DRC)

Summary
-------

Avoid processing client retransmits of non-idempotent operations.

Owners
------

Rajesh Amaravathi <rajesh@redhat.com>

Current status
--------------

Currently, there is no implementation of DRC in GlusterFS

Detailed Description
--------------------

Idempotent operation is one where the same request can be safely repeated, E.g: Read, stat, lookup. Non-idempotent operations can succeed only once. E.g: Write, Rename, Unlink, Create. In case where non-idempotent operations are retransmitted due to network error, etc, the processing of the duplicate request can be unsuccessful at the least, and disastrous at worst (think truncates), leading to data loss/corruption. To avoid such duplicate processing of the same request, we need to cache the rpc requests and their replies so that we can send the cached reply back to the client instead of reprocessing it.

Benefit to GlusterFS
--------------------

This feature adds resilience to rpc retansmissions of non-idempotent operations in NFS (for now).

Scope
-----

### 1. Nature of proposed change

Proposed implementation mostly involves modifications to rpc code.

### 2. Implications on manageability

This change should be transparent to non-server xlators. The server-type xlators like nfs and protocol/server should have separate initialization and volume set hooks.

### 3. Implications on presentation layer

None.

### 4. Implications on persistence layer

None.

### 5. Implications on 'GlusterFS' backend

None.

### 6. Modification to GlusterFS metadata

May need to have internal hidden files for persistence and cluster awareness capabilities\[future features\].

### 7. Implications on 'glusterd'

Some options for configuration of DRC will be added to glusterd/cli.

How To Test
-----------

Need to induce rpc retransmissions artificially to test this feature. One can use gdb for testing, or tcpdump and other software which have the capability to re-transmit rpc requests at will.

User Experience
---------------

None.

Dependencies
------------

None.

Documentation
-------------

There's very little documentation on the web regarding DRC. Current open-source implementations(e.g, linux kernel) are good starting points.

Status
------

Patch ready, waiting for review.

Comments and Discussion
-----------------------

On devel mailing lists.
