There are many ways to contribute to Cairo-Dock, depending on your skills, interests and free time :)


# Using, testing and reporting issues

You can already help a lot by just using Cairo-Dock and reporting any issues you experience. Cairo-Dock has tons of features and supports a wide range of desktop environments; however, this means that we cannot always test all configurations, and easily there can be bugs that happen under specific conditions. Please open a new [issue](https://github.com/Cairo-Dock/cairo-dock-core/issues) if you experience any problems, or if you feel a particular feature is missing. You can also use the [Discussions](https://github.com/Cairo-Dock/cairo-dock-core/discussions) page for more general questions and suggestions.

If you are able to compile Cairo-Dock from source, it is very helpful if you regularly update it based on the latest [master branch](https://github.com/Cairo-Dock/cairo-dock-core/tree/master) and thus can help spotting any regressions early. Alternatively, if you're on Ubuntu, you can use our [unstable PPA](https://launchpad.net/~cairo-dock-team/+archive/weekly) that gets regularly updated based on the latest development version.

Beyond everyday usage, if you are willing to invest some extra effort, it is really helpful if you're able to try out Cairo-Dock under an alternative DE / WM and report any problems you experience. Also, testing alternate settings / themes is very helpful. If you'd like to experiment with Cairo-Dock without messing up your regular settings, you can set an alternative configuration directory by running it from a terminal and either:
 - using the `-d` command line option, e.g. `cairo-dock -d ~/config-test`
 - setting the `XDG_CONFIG_HOME` environment variable, e.g. `env XDG_CONFIG_HOME=$HOME/config-test cairo-dock`

## How to report bugs

 - Please first read the [Troubleshooting](https://github.com/Cairo-Dock/cairo-dock-core/wiki/Troubleshooting) section to see whether it is an already known issue.
 - Also please check the existing [issues](https://github.com/Cairo-Dock/cairo-dock-core/issues)
 - Please try to include as much information as possible, even if it seems obvious. Especially important are the desktop environment / window manager / Wayland compositor you're running, the version of Cairo-Dock, the theme / settings you use and the graphics card you have. If possible, copy the contents of the "Technical info" page from the About dialog (right click on the dock -> Cairo-Dock -> About) or the summary information that gets printed out when you start Cairo-Dock
 - By default, Cairo-Dock will try to restart itself if it crashes. So a bug that results in a crash might manifest itself as just some strange behavior (the dock "blinks" for a moment, dialogs / menus disappear, settings or themes not applied). You can disable this by running Cairo-Dock from a terminal as `cairo-dock -T`, and confirm that what you see is indeed a crash
 - It is very helpful if you're able to compile the latest version (the [master](https://github.com/Cairo-Dock/cairo-dock-core/tree/master) branch on Github) and also any fix we might propose. However, even if you're not able to, reporting an issue is very useful -- we will hopefully be able to reproduce and fix it.
 - If the issue is a crash, it is helpful if you are able to run (possibly a debug build) in gdb and provide a stacktrace. You can find more information on how to do this on our [old wiki](http://wiki.glx-dock.org/?p=ddd) (I'm planning to move this info to the new wiki as well)


# Editing the Wiki

Anyone should be able to edit content in this Wiki (but let us know if you have problems). You can help out by adding any important content that you feel is currently missing.
 - Had some issues [installing](https://github.com/Cairo-Dock/cairo-dock-core/wiki/Installation) or [compiling](https://github.com/Cairo-Dock/cairo-dock-core/wiki/Compiling-from-source) Cairo-Dock? Feel free to update the information on these pages to be more accurate. It is especially 
 - Are you maintaining a Cairo-Dock package? Feel free to add a link on the [Installation](https://github.com/Cairo-Dock/cairo-dock-core/wiki/Installation) page! Also, please consider editing the [Packaging](https://github.com/Cairo-Dock/cairo-dock-core/wiki/Packaging) page with any useful information that you found out. 
 - Were you able to run Cairo-Dock on a new Wayland compositor? Please consider adding the relevant information and a link to the [Wayland support](https://github.com/Cairo-Dock/cairo-dock-core/wiki/Wayland-support) page
 - Did you encounter an issue that likely affects other users? Please consider adding some information and any workarounds to the [Troubleshooting](https://github.com/Cairo-Dock/cairo-dock-core/wiki/Troubleshooting)
 - Do you have useful information to share with other Cairo-Dock users? Feel free to add it to the [Tips & tricks](https://github.com/Cairo-Dock/cairo-dock-core/wiki/Tips-&-tricks) page (which is currently empty)
