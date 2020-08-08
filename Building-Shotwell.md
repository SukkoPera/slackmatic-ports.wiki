**NOTE: The following are OLD NOTES, probably they do not apply anymore**

# Compiling Shotwell

http://www.yorba.org/projects/shotwell/install/

Included in Slackware 14.1:
    • glib-2.0 (2.33)
    • m4 (1.4.13)
    • gtk+-3.0 (3.6.0)
    • libgphoto2 (2.4.2 or 2.5.1)
    • libexif (0.6.16)
    • libsoup-2.4 (2.26.0)
    • libxml-2.0 (2.6.32)
    • desktop-file-utils (0.13 or higher)
    • gstreamer-1.0
    • gstreamer-base-1.0
    • sqlite3 (3.5.9)

Compiled:
    1. vala (0.18.1)
    2. gee-0.8 (0.8.0)
    3. gexiv2 (0.5)
    4. libraw (0.13.2)
    5. rest-0.7 (0.7)
    6. gstreamer - Dependencies of webkit, 14.1’s version 0.10 is too old. Should be parallel installable
    7. gst-plugins-base - Ditto
    8. webkitgtk-3.0 (1.4.0)
    9. shotwell - vala 0.20.1 needed, with the patch that make it non-dirty

Skipped:
    • gio-unix-2.0 (2.20) - Included in glib
    • gmodule-2.0 (2.24.0) - Included in glib
    • gstreamer-pbutils-1.0 - Included in gst-plugins-base
    • gudev-1.0 (145) - http://sourceforge.net/projects/gudev/ Skipped for the moment, seems not cause any problems

Other:
    • dconf - Needed to store gconf settings in gtk