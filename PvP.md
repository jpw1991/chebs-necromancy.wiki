PvP is possible since 4.5.0.

## Overview

To participate in PvP:

1. Have your admin set `PvPEnabled` to true on the server (in the configuration settings for the mod -> General (Server Synced)).
2. Players can use the PvP options window (F7) or console commands to configure their settings.

![pvp_options](https://github.com/user-attachments/assets/4ff20b0c-2d2f-4cb3-8a2c-ab84d41aa63d)

## PvP Commands

These commands can be used by clients to tell the server who their minions should be friendly/hostile to. This is offered as an alternative to the GUI interface.

Command | Arguments | Description
--- | --- | ---
`chebgonaz_pvp_friend_list` | | Lists your current allies.
`chebgonaz_pvp_friend_add` | `[name] ...` | Add an ally. More than one can be registered at once eg. `chebgonaz_pvp_friend_add Jane John Moe`
`chebgonaz_pvp_friend_remove` | `[name] ...` | Remove an ally. More than one can be removed at once eg. `chebgonaz_pvp_friend_remove Jane John Moe`
