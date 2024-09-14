# General

### X11 vs Wayland

The default desktop environment on a growing number of Linux distributions uses Wayland, which is currently only supported be the beta version of Cairo-Dock (3.5.99; see the [Installation](https://github.com/Cairo-Dock/cairo-dock-core/wiki/Installation) page) and only on a limited set of compositors (see [here](https://github.com/Cairo-Dock/cairo-dock-core/wiki/Wayland-support)). If you are experiencing strange issues, it is worth checking if your are running a supported setup. To check if you are running Wayland, refer to the `XDG_SESSION_TYPE` environment variable, i.e. run the following in a terminal:
```
echo $XDG_SESSION_TYPE
```

### OpenGL vs Cairo

Typically OpenGL is supported on most hardware from the past 10-15 years. Still, if you experience issues, especially glitches with rendering, it is worth trying to run the dock in a Cairo-only mode. This can be achieved by running Cairo-Dock from the terminal with the `-c` flag:
```
cairo-dock -c
```
or by selecting the "Cairo-Dock (Fallback Mode)" from the system menu, and then selecting "no" in the dialog. If the default setting is to run Cairo-Dock with OpenGL, it can also be changed by starting it with:
```
cairo-dock -A
```
and saving the new selection.

### Compositioning manager

On X11, Cairo-Dock requires compositioning for proper functioning (without it, you will see a black rectangle around it). Most common window managers support this, but it might need to be specifically enabled in their settings. Some lightweight window managers (such as Openbox) do not, and you need to run a separate compositor, such as [xcompmgr](https://gitlab.freedesktop.org/xorg/app/xcompmgr/) or [picom](https://picom.app/).

### Stable vs beta version

While generally it's recommended to use the stable version, the beta version contains some additional bug fixes that could not be easily backported to the stable version. If you experience an issue with the stable version, it can be worth trying the beta to see if it's already fixed there.


# Common issues

### Two (or more) docks

This can happen if Cairo-Dock is started multiple times, maybe because multiple autostart methods are active. See [here](https://github.com/Cairo-Dock/cairo-dock-core/wiki/Running#starting-cairo-dock-at-login) for common methods to start Cairo-Dock, and ensure that only one of them is used. Specifically, if using the desktop session provided with Cairo-Dock, then it should not be added to XDG or systemd autostart.

### Black background

This is caused by the lack of compositioning on X11, see above.

### Wrong / random position

If Cairo-Dock shows up in an unexpected position, this is most likely the consequence of running it on an unsupported Wayland compositor (or running an unsupported version). See [here](https://github.com/Cairo-Dock/cairo-dock-core/wiki/Wayland-support) for more info. On X11, the dock can be freely moved by ALT + drag with the left mouse button, and the position should be remembered.

### Too small or blurry icons / text

Support for HiDPI screens on X11 is incomplete, this can cause reduced quality rendering.

### The dock disappeared

It is possible that the auto-hide feature is activated. Typically, Cairo-Dock can be recalled by moving the mouse to the edge of the screen where it would normally appear. Auto-hide can be disabled in the [settings](https://github.com/Cairo-Dock/cairo-dock-core/wiki/Configuration). It is also possible that the dock is hidden by an open window. Try moving any open window out of the way. You can [configure](https://github.com/Cairo-Dock/cairo-dock-core/wiki/Configuration) the dock to appear always on top or reserve space for itself. You can also use the "ShowDock" DBus method to reveal a hidden dock, e.g. by running the following from a terminal:
```
dbus-send --session --dest=org.cairodock.CairoDock /org/cairodock/CairoDock org.cairodock.CairoDock.ShowDock int32:1
```

### The dock stays in front of fullscreen apps

This should not happen and is likely a bug in your window manager / compositor. You can use the quick-hide feature to get rid of it (right click anywhere and it's in the "Cairo-Dock" submenu).




