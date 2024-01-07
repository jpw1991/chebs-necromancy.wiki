# Console Commands

Cheb's Necromancy provides users and admins with some commands to help them deal with unruly minions. All commands are prefixed with `chebgonaz` so you can be sure it's a command from this mod and not another one.

Admin-Only | Command | Arguments | Description
--- | --- | --- | ---
No | `chebgonaz_killallminions` | | Kills all minions of all types that belong to the player using the command. The range is very large but can't reach all minions in the entire world.
Yes | `chebgonaz_killallminions` | `f` | Invoking the command with the `f` argument bypasses the ownership check - destroying everyone's minions.
No | `chebgonaz_killallneckros` | | Kills all Neckro Gatherers that belong to the player using the command. The range is very large but can't reach all minions in the entire world.
Yes | `chebgonaz_killallneckros` | `f` | Invoking the command with the `f` argument bypasses the ownership check - destroying everyone's Neckros.
Yes | `chebgonaz_setminionownership` | `player`, `radius` | Changes the ownership of all minions in the radius to the specified player and also scales them to that player's necromancy level.
No | `chebgonaz_summonallminions` | | Summons all minions that belong to the player to their location. The range is very large but can't reach all minions in the entire world.

## PvP Commands

These commands can be used by clients to tell the server who their minions should be friendly/hostile to.

Command | Arguments | Description
--- | --- | ---
`chebgonaz_pvp_friend_list` | | Lists your current allies.
`chebgonaz_pvp_friend_add` | `[name] ...` | Add an ally. More than one can be registered at once eg. `chebgonaz_pvp_friend_add Jane John Moe`
`chebgonaz_pvp_friend_remove` | `[name] ...` | Remove an ally. More than one can be removed at once eg. `chebgonaz_pvp_friend_remove Jane John Moe`