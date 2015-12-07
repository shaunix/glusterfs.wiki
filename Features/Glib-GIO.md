# GLib/GIO Integration

When you are interested in working on this feature, please copy the contents of the [Feature Template](Features/Feature_Template "wikilink") into this page and complete the text.

### Proposal Summary

It would be very user friendly if the GNOME file browser (Nautilus) offers support to connect to Gluster Volumes. Other protocols like SMB/CIFS, WebDav, FTS and SSH are available already. It should be possible to write a new GNOME module that uses libgfapi to connect/browse Gluster volumes.

**Proposed by:** *Niels de Vos <ndevos@redhat.com>*

### Upstream Discussions

This proposal is more of a GNOME development task than it is for Gluster. Obviously Gluster would benefit when it is more user friendly for normal desktop users. While working on this, you should get in touch with the GNOME community and developers that work on GIO.

### More Information

-   [GNOME 3 and onwards should use GIO instead of GnomeVFS](https://developer.gnome.org/platform-overview/2.91/gio.html.en)
-   [Migration from GnomeVFS to GIO](https://developer.gnome.org/gio/stable/ch31.html)
-   GNOME Nautilus file browser and other GNOME applications that use GIO
-   [samba/vfs\_glusterfs.c](https://git.samba.org/?p=samba.git;a=blob;f=source3/modules/vfs_glusterfs.c;hb=HEAD) integration with libgfapi

