Changelog:
- Some packages start depending on systemd with this version :(: mate-control-center and mate-system-monitor. Pre-built versions from 1.26 still seem to work.
- caja-python removed?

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
* caja-dropbox
* caja-extensions
  * Depends on gupnp for uPNP sendto plugin, (still true?)
* python-caja

RESTART X

### Extra Packages
* mate-system-monitor
  * Depends on: libgtop?, libsigc++, glibmm, cairomm, pangomm, atkmm, gtkmm, libwnck
* atril
  * Depends on: webkitgtk
* engrampa
* eom
* mate-applets
  * Dependes on: libcpupower (built from kernel sources, tools directory)
* mate-sensors-applet
* mate-calc
* mate-terminal
  * Depends on: vte 2.91 (AKA 0.38.x)
* mate-user-share
* mate-utils
  * Depends on: libgtop
* mozo
* pluma
  * Depends on: enchant
* pluma-plugins
