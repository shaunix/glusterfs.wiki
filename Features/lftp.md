# LFTP

When you are interested in working on this feature, please copy the contents of the [Feature Template](Features/Feature_Template "wikilink") into this page and complete the text.

## Proposal Summary

[lftp](http://lftp.yar.ru/) is a sophisticated FTP client. It does not only support FTP, but also HTTP, SSH/SFTP and others. Extending lftp to support direct access to Gluster Volumes would be very welcome. This would allow lftp to be used without FUSE mounts when up- or downloading files.

**Proposed by:** *Niels de Vos <ndevos@redhat.com>*

## Upstream Discussions

The upstream for lftp is located at GitHub: <https://github.com/lavv17/lftp>

## More Information

-   lftp is written in C++
-   the [<file://> protocol implementation](https://github.com/lavv17/lftp/blob/master/src/FileAccess.cc) could likely be used as starting point
-   [samba/vfs\_glusterfs.c](https://git.samba.org/?p=samba.git;a=blob;f=source3/modules/vfs_glusterfs.c;hb=HEAD) integration with libgfapi

