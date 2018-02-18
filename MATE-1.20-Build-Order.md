This also works fine for MATE 1.20.

Changelog: http://mate-desktop.org/blog/2018-02-07-mate-1-20-released/

See http://wiki.mate-desktop.org/status:1.20 (Not working ATM):

### Core Packages

* mate-common
* mate-desktop
* mate-user-guide
* libmatekbd
* libmatemixer
* libmateweather
* mate-icon-theme
* caja
  * Depends on: exempi (optional)
* mate-polkit
* marco
  * Depends on: zenity
* mate-settings-daemon
* mate-session-manager
* mate-menus
* mate-panel
  * Depends on: libwnck (v3 for GTK+3)
* mate-backgrounds
* mate-themes
* mate-notification-daemon
* mate-control-center
* mate-screensaver
* mate-media
* mate-power-manager
* mate-system-monitor
  * Depends on: libgtop?, libsigc++, glibmm, cairomm, pangomm, atkmm, gtkmm, libwnck

### Extra Packages

* atril
  * Depends on: webkitgtk 2.3.5, 2.7.x won't work
* caja-dropbox
* caja-extensions
  * Depends on gupnp for uPNP sendto plugin, could not still build this (???)
* engrampa
* eom
* mate-applets
  * Dependes on: libcpupower (built from kernel sources, tools directory)
* mate-icon-theme-faenza
* ~~mate-indicator-applet~~
* ~~mate-netbook~~
* mate-sensors-applet
* mate-terminal
  * Depends on: vte 2.91 (AKA 0.38.x)
* mate-user-share
* mate-utils
  * Depends on: libgtop
* mozo
  * Same for GTK+2/3
* pluma
  * Depends on: enchant
* python-caja