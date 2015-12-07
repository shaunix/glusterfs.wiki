Feature
-------

Geo Replication Hooks

Summary
-------

We already have volume lifecycle hooks where the user can inject it's own scripts, both before and after, the different volume actions (add, remove, start, stop, etc)

I would like to propose the same mechanism for georeplication. Here, I would like to have a hook-script called (when present), when a file is selected for actual replication (new or changed or deleted). The script should be called with the full file path and the operation (new, changed, deleted) as the parameters.

Owners
------

Fred van Zwieten

Current status
--------------

Proposal

Detailed Description
--------------------

There should be 4 hooks per volume (if possible):

-   Pre Replication on Source
-   Post Replication on Source
-   Pre Replication on Destination
-   Post Replication on Destination

When the error level from the Pre Replication hooks is non-zero value, the replication of that file should be aborted with the reason logged.

The pre replication hooks must be synchronous, the post could eventually be implemented a-synchronous.

Of course this has (potentially serious) consequences for replication performance, but that is ultimately the choice of the end-user. If their script corrupts the target somehow, it can be corrected by doing a full resync without the hook scripts.

This mechanism also works with the new geo replication engine working in parallel per brick. It would be nice to have all the hook scripts auto synced over all nodes involved in the volume somehow.

As geo replication is written in Python with rsync as it's engine, I suspect that the basic implementation could be rather easy. If, because of the nature of geo-replication implementation, it is not possible to have hooks on the target nodes, hooks on the source nodes could suffice They then do actions on the target nodes from the source nodes remotely through, for example, ssh. It's up to the end-user.

Benefit to GlusterFS
--------------------

With this mechanism in place, end-users can build their own logic around geo replication. For example, it could be used to save the previous version of a file to another location before the replication is done. In that case we would implement this on the target nodes as a pre-script. We could then in this hook script, for example, append a date-time to the file extension or something like that. It is also possible to have some notification mechanism implemented: If file X or a file in dir Y is being replicated as changed or created or deleted: notify Z.

The benefit is that it is a simple method to enable geo replication customization by the end-user thereby minimizing the need to build tailor-made features in the glusterfs product itself.

Scope
-----

### Nature of proposed change

Georeplication code

### Implications on manageability

None (AFAICS)

### Implications on presentation layer

None (AFAICS)

### Implications on persistence layer

None (AFAICS)

### Implications on 'GlusterFS' backend

None (AFAICS)

### Modification to GlusterFS metadata

None (AFAICS)

### Implications on 'glusterd'

None (AFAICS)

How To Test
-----------

Create some dummy hook scripts that only log their call time-based into a logfile. Analyse the logfile.

User Experience
---------------

Proposed location for geo-replication hooks:

-   /var/lib/glusterd/hooks/geosync/pre
-   /var/lib/glusterd/hooks/geosync/post

scripts have this format:

-   Sxx-<volumename>.sh

The xx is the sequence number. All scripts for volume <volumename> get executed in the sequence of the sequence numbers. If no scripts for volume <volumename> exists, no scripts get executed. If these scripts need to get created/deleted automaticly when a volume is created or removed, this could be facilitated by the volume lifecycle hook scripts.

Dependencies
------------

None (AFAICS)

Documentation
-------------

This should be documented in de Admin Guide

Status
------

Proposal

Comments and Discussion
-----------------------

<Follow here>
