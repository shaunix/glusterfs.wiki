([Back to 3.4 planning page](Planning34 "wikilink")?)

Feature

` `<notify Support>

1 Summary

Inotify is a File system event monitoring tool which is is essential for many types of programs ranging from file managers to security tools. When applied to areas such as performance monitoring, debugging, and automation, inotify is a powerful mechanism for monitoring Linux file systems. Inotify record file system events in real time with minimal performance overhead. In GlusterFS based database search projects, indexing can be triggered automatically on receiving file system change notification from inotify.

2 Owners

` `<Amit Chauhan>

3 Current status

Currently Inotify is not supported in GlusterFS

4 Detailed Description

When applied to areas such as performance monitoring, debugging, and automation, inotify is a powerful mechanism for monitoring Linux file systems. Inotify record file system events in real time with minimal performance overhead. In GlusterFS based database search projects, indexing can be triggered automatically on receiving file system change notification from inotify.

5 Benefit to GlusterFS

` performance monitoring, debugging, and automation(such as indexing data base on receive of inotify event)`

6. Scope

6.1. Nature of proposed change

`  modification to existing code`

6.2. Implications on manageability

`  `<Glusterd, GlusterCLI,...>

6.3. Implications on presentation layer

`  NFS/SAMBA/UFO/FUSE/libglusterfsclient Integration`

6.4. Implications on persistence layer

`  LVM, XFS, RHEL ...`

6.5. Implications on 'GlusterFS' backend

` No change in brick's data format, layout changes`

6.6. Modification to GlusterFS metadata

` No change in extended attributes used, internal hidden files to keep the metadata...`

6.7. Implications on 'glusterd'

`No change in persistent store, configuration changes, brick-op...`

7 How To Test

`Any change in file system will be notified`

8 User Experience

`  no change in Changes in CLI, effect on User experience...`

9 Dependencies

` No Dependencies identified yet`

10 Documentation

` Open Source docs available for inoify (Also /usr/src/linux/inotify.h)`

11 Status

`  In development`

12 Comments and Discussion

` `<Comments are invited>
