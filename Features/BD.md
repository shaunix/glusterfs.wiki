Feature

BD Xlator - Block Device translator

1 Summary

`  Add a new server storage xlator 'bd'. Intention of`
`  this xlator is to export block devices as regular files to`
`  the gluster client.`

2 Owners

` M. Mohan Kumar `<mohan@in.ibm.com>

3 Current status

` Patchset accepted`

4 Detailed Description

`  Goal of this translator is to use logical volumes to store`
`  VM images and expose them as files to QEMU/KVM.`
`  Given Volume group is represented as directory and logical`
`  volumes as files. All logical volumes of a Volume group are`
`  listed as files under volume group directory.`
`  By exporting LUNs/LVs as regular files, it becomes possible`
`  to:`
`    * Associate each VM to a LV/LUN`
`    * Use file system commands like cp to take copy of VM`
`      images`
`    * Create linked clones of VM by doing LV snapshot at server`
`       side`
`    * Implement thin provisioning by developing a qcow2`
`      translator`
`  As of now this patchset maps only logical volumes. BD Mapper`
`  volume file specifies which Volume group to export to the`
`  client. BD xlator exports    the volume group as a directory`
`  and all logical volumes under that as regular files.`
`  BD xlator uses lvm2-devel APIs for getting the list of Volume`
`  Groups and Logical Volumes in the system.`

5 Benefit to GlusterFS

` GlusterFS can be used as filesystem to host VM images with`
` specific features like taking snapshot etc.`

6. Scope

6.1. Nature of proposed change

`  A new server storage xlator is added.`

6.2. Implications on manageability

`  Gluster CLI will be updated to create volume with BD capability.`

6.3. Implications on presentation layer

6.4. Implications on persistence layer

6.5. Implications on 'GlusterFS' backend

6.6. Modification to GlusterFS metadata

6.7. Implications on 'glusterd'

7 How To Test

-   Topics
    -   Creating a BD volume
    -   Using BD volume
    -   Using offloaded operations of BD volume
    -   AIO

<!-- -->

-   Create a **VG**(Volume Group in LVM terminology) named **bd-vg**
    -   Create a BD volume **bdvol** by using ? option in volume create
    -   gluster volume create bdvol host:/brick/bdvol?bd-vg
        -   Above command creates Gluster volume **bdvol** using posix brick **/brick/bdvol** and VG **bd-vg**
    -   gluster volume start bdvol

<!-- -->

-   Using BD volume
    -   Mount BD volume
        -   mount -t glusterfs host:/bdvol /media
    -   Create a posix file
        -   touch /media/file

<!-- -->

-   Create a LV and map that LV to posix **file**
    -   setfattr -n **user.glusterfs.bd** -v "lv:64MB" /media/file
        -   **user.glusterfs.bd** is a BD special xattr that is used to create a new LV and map that LV to given posix file.
        -   Above command creates a new LV in the VG and maps posix file *'file* to it. Here after accessing posix file 'file' results in accessing mapped LV.
        -   **user.glusterfs.bd** takes values "lv|thin\[:SIZE\]". If size not specified default extent size is used.
        -   Now 'lvdisplay bd-vg' should list a new LV with 64MB size. Name of the LV is gfid of the file **file**
    -   If VG has a thin-pool, you can create a thin lv by
        -   setfattr -n user.glusterfs.bd -v "thin:64MB" /media/thin
    -   This LV can be passed to QEMU
        -   -drive file=gluster://host/bdvol/**file**,if=virtio

<!-- -->

-   Offloaded operations
    -   Server offloaded copying of file **file** to new file **file-cp** is done by
        -   touch /media/file-cp
    -   Get gfid of new file file-cp
        -   getfattr -n glusterfs.gfid.string /media/file-cp
    -   Clone file to file-cp (server offloaded copy)
        -   setfattr -n **clone** -v 'gfid-of-file-cp' /media/file
    -   Snapshot
        -   touch /media/file-snapshot
    -   Get gfid of new file file-snapshot
        -   getfattr -n glusterfs.gfid.string /media/file-snapshot
    -   Take snapshot of file to file-snapshot (server offloaded snapshot)
        -   setfattr -n **snapshot** -v 'gfid-of-file-snapshot' /media/file
    -   Merging snapshot to the origin
        -   setfattr -n **merge** -v "anything-but-not-null" /media/file-snapshot
        -   Above command merges file-snapshot (ie changed made in file-snapshot) to file and removed file-snapshot and associated snapshot LV.
    -   Listing origin of a given snapshot
        -   getfattr -n **list-origin** /media/file-snapshot
        -   Above command displays gfid of **file**
    -   Zero copy
        -   Similar to POSIX zero copy

<!-- -->

-   Enabling AIO support for BD
    -   gluster volume set bdvol storage.bd-aio on

7.1 What to test

-   Install a distribution on a file(LV) that resides on GlusterFS BD volume
-   Boot installed distribution from the file(LV)
-   Create a clone of the LV and boot from cloned LV
-   Create snapshot of the LV and from snapshot LV

8 User Experience

9 Dependencies

` lvm2-devel library is needed by BD xlator`

10 Documentation

-   Bharata's BD xlator blog <http://raobharata.wordpress.com/2013/11/27/glusterfs-block-device-translator/>

11 Status

`  Merged`

12 Comments and Discussion

*Comments for bd map xlator v1*

-   -   Where does the code currently reside? -JMW
    -   JMW Patches are in gerrit <http://review.gluster.com/3551>

