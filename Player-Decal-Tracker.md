The Player Decal Tracker plugin is included with the game and provides a way to tell who sprayed which decal.

It works much like the AMXX Spray ID plugin, but has different options available.

This plugin uses a minimum admin level of ADMIN_YES, requiring that all players using commands be listed in the admins file.

## [](#console-commands)Console Commands

As with all console commands in plugins, a dot is prefixed to the given name, and the console command namespace is prefixed before that.

The following commands are available:

| Command | Description |
| --- | --- |
| visible_level | The admin level at which these messages become visible. Default 0, must be between ADMIN_NO and ADMIN_OWNER (0-2 inclusive). |

## [](#plugin-configuration)Plugin Configuration

No configuration file exists for this plugin.

## [](#notes)Notes

1.  This plugin uses console commands and thus, requires a console command namespace to be set in the plugin list file.

## [](#future-changes)Future changes

Possible updates to this plugin as follows:

*   Make constants configurable (spray lifetime, message lifetime, etc)
*   More options for visibility level
*   HUD message instead of client print