This also works fine for MATE 1.12 and 1.14.

See http://wiki.mate-desktop.org/status:1.10:

### Core Packages

* mate-common
  * Same for GTK+2/3
* mate-desktop
* libmatekbd
* libmatemixer
  * Same for GTK+2/3
* libmateweather
* mate-icon-theme
  * Same for GTK+2/3
* caja
  * Depends on: libunique (v3 for GTK+3), exempi (optional)
* mate-polkit
* marco
  * Depends on: zenity
* mate-settings-daemon
* mate-session-manager
* mate-menus
  * Same for GTK+2/3
* mate-panel
  * Depends on: libwnck (v3 for GTK+3)
* mate-backgrounds
  * Same for GTK+2/3
* mate-themes-gtk3.x
  * Only for GTK+3
* mate-notification-daemon
* mate-control-center
* mate-screensaver
* mate-media
* mate-power-manager
* mate-system-monitor
  * Depends on: libgtop?, libsigc++, glibmm, cairomm, pangomm, atkmm, gtkmm
  * Since 1.14 this is always GTK+3 and thus also depends on libwnck

### Extra Packages

* atril
  * Depends on: webkitgtk 2.3.5, 2.7.x won't work
* caja-dropbox
  * Same for GTK+2/3
* caja-extensions
  * Depends on gupnp for uPNP sendto plugin, could not still build this
* engrampa
* eom
* mate-applets
  * Dependes on: libcpupower (built from kernel sources, tools directory)
* mate-icon-theme-faenza
* mate-indicator-applet
* mate-netbook
* ~~mate-netspeed~~
  * Removed since 1.14
* mate-sensors-applet
* mate-terminal
  * Depends on: vte 2.90 (AKA up to 0.36.4) for GTK+3
* mate-user-guide
* mate-user-share
* mate-utils
  * Depends on: libgtop
* mozo
  * Same for GTK+2/3
* pluma
  * Depends on: enchant
  * --enable-python requires pygtksourceview
* python-caja
  * Same for GTK+2/3