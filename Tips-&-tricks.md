This page currently has only a couple of items -- feel free to add any content that you feel will be useful to users of Cairo-Dock!

Currently, information is organized by desktop environment / compositor.

# KDE / Plasma

## How to get rid of the panel in KDE Plasma

If you're using Cairo-Dock in the KDE Plasma environment, you might decide that you don't need the built-in panel anymore. You can easily get rid of it (tested on Plasma version 6.5.2):
 - Right click anywhere on the panel
 - Select "Show panel configuration"
 - In the "Panel settings" window that comes up, click "Delete this panel"
 - If needed, click "Exit edit mode" in the remaining window showing the desktop

<img width="683" height="384" alt="Screenshot_20251108_131305" src="https://github.com/user-attachments/assets/a2c8540d-53e0-4637-af82-e6358b3a4681" />

### How to restore the panel

If you change your mind and decide you need the panel back, you can restore it:
 - Right click on the desktop
 - Select "Enter edit mode" from the menu
 - Click on "Add Panel" in the top part of the window that comes up
 - Select the type of panel you need
 - Click "Exit Edit Mode" (if needed)

<img width="683" height="384" alt="Screenshot_20251108_131529" src="https://github.com/user-attachments/assets/f0277b96-8d17-4263-bb3f-42a1f386930a" />

# Wayfire

## Setting desklet positions

On Wayfire, you can use the [window-rules plugin](https://github.com/WayfireWM/wayfire/wiki/Configuration#window-rules) to set a default position for desklets and also to keep them on top (or below). E.g. to set a specific position for the "clock" plugin, add the following to the `[window-rules]` section of your `wayfire.ini` configuration:

```
cd_clock = on created if title is "cairo-dock-desklet-clock" then move 1100 40
```

Note: this only sets an initial position; you can still move the desklet to a new position by dragging it afterwards.

The window title of any desklet will start with "cairo-dock-desklet-" followed by the plugin name. You can match individual plugins as in the example above (e.g. to set their position), or you can match all desklets using the `contains` clause. E.g. to make all desklets appear always on top and sticky (appear on all workspaces), add the following:

```
cd_desklet_on_top = on created if title contains "cairo-dock-desklet" then set always_on_top
cd_desklet_sticky = on created if title contains "cairo-dock-desklet" then set sticky
```

## Present a window group on click

When you click on an icon that represents a group of windows (with a subdock), it is possible to trigger Wayfire's [scale](https://github.com/WayfireWM/wayfire/wiki/Configuration#scale) plugin to display an overview of all windows in this group. In Cairo-Dock's settings, this feature is enabled by selecting the "Present windows preview on click when several windows are grouped together" option in the "Taskbar" settings (only in advanced mode). However, to make this feature work, you need to compile and install an additional plugin for Wayfire, currently available at https://github.com/dkondor/wayfire-scale-ipc (see the installation instructions there). After installing, you need to enable it in WCM ("Scale IPC addon"). Make sure to also enable the "IPC" plugin as that is also required to make this work.

<img width="1001" height="609" alt="Screenshot_20251214_150956" src="https://github.com/user-attachments/assets/79ceebbb-25e8-4278-bce7-35c79336b18e" />



