([Back to 3.5 planning page](Planning35 "wikilink"))

Feature
-------

Rebalance and Remove-brick Status/Stop statistic in better way.

Summary
-------

This Feature Regarding the separation of status statistics of Rebalance and Remove-brick in a better way.

Owners
------

Gaurav Kumar Garg <ggarg@redhat.com>

Current status
--------------

Currently when user start rebalance operation after that if user start remove-brick operation then status statistics of previous rebalance operation replaced by remove-brick status statistics. Same behaviour is observed with first starting remove-brick operation then starting rebalance operation.

Currently when the user executes the Rebalance or a Remove-brick start command and consequently executes the Rebalance/Remove brick Stop command, then executing the rebalance or remove-brick status command fails to display the statistics of the rebalance or remove-brick status.

Detailed Description
--------------------

Both the rebalance and remove-brick operations use the same "rebal" structure for storing remove-brick and rebalance status statistics.

When the user executes the Rebalance Start command, after completion of the Rebalance operation, the DHT notifies glusterd that the rebalance operation is complete. Glusterd stores the statistics of the rebalance status in rebal structure in volinfo object. When the user executes rebalance status command, it reads the rebalance status statistics from that rebal structure and sends it to the CLI. Consequently if the user executes the rebalance stop command, the rebalance status statistics information gets cleared from volinfo object. As a consequence, when the user executes the rebalance status command, an error appears on the CLI that rebalance process did not start. Same behaviour is observed with the remove-brick command. If the user executes the remove-brick start command, it notifies the DHT to run the rebalance process internally ( it migrates the data from the brick mentioned in the remove-brick command). When rebalance is complete, it notifies glusterd and updates the rebalance or remove-brick status statistics in the volinfo object. Same behaviour is observed with the rebalance command.

What is currently happening in the CLI side:

Upon executing the remove-brick stop/status command:

1.Inside the function - gf\_cli\_remove\_brick(), the enum GLUSTER\_CLI\_DEFRAG\_VOLUME is sent to glustrerd.

2.Glusterd use this enum "GLUSTER\_CLI\_DEFRAG\_VOLUME" and search appropriate equivalent function for this enum. it will search "glusterd\_handle\_defrag\_volume" function.

3. user executing remove-brick operation but glusterd searching "glusterd\_handle\_defrag\_volume" function which is equivalent to rebalance operation . this behaviour is incorrect.

What is currently happening in the Glusterd side:

Upon executing the remove-brick stop/status command:

1. Staging operation , all the validating check done in "glusterd\_op\_stage\_rebalance" which is equivalent to rebalance operation.

2. glusterd uses “ glusterd\_rebalance\_t rebal; “ object for storing statistics of rebalance and remove-brick. It retains rebalance or remove-brick status information in “rebal” object until user will start new rebalance or remove-brick task. If user issue rebalance on volume then it will store statistics of rebalance in volinfo object. And if user again issue remove-brick task then it will clear previous statistics of rebalance in “volinfo.rebal” object and store fresh statistics of remove-brick status.

Benefit to GlusterFS
--------------------

<Describe Value additions to GlusterFS>

Scope
-----

### Nature of proposed change

<modification to existing code, new translators ...>

### Implications on manageability

<Glusterd, GlusterCLI, Web Console, REST API>

### Implications on presentation layer

<NFS/SAMBA/UFO/FUSE/libglusterfsclient Integration>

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

<Changes in CLI, effect on User experience...>

Dependencies
------------

<Dependencies, if any>

Documentation
-------------

<Documentation for the feature>

Status
------

<Status of development - Design Ready, In development, Completed>

Comments and Discussion
-----------------------

<Follow here>
