here are skinsrestorer commands.

## Table Of Contents
- [User cmds](https://github.com/Th3Tr0LLeR/SkinsRestorer---Maro/wiki/commands#user-commands)
- [Admin cmds](https://github.com/Th3Tr0LLeR/SkinsRestorer---Maro/wiki/commands#Admin-Commands)
- [Old User cmds](https://github.com/SkinsRestorer/SkinsRestorerX/wiki/cmds-%26-perms/#old-user-commands)
- [Old Admin cmds](https://github.com/SkinsRestorer/SkinsRestorerX/wiki/cmds-%26-perms/#old-admin-commands)

- [Old Config cmds](https://github.com/Th3Tr0LLeR/SkinsRestorer---Maro/wiki/commands#Config-Commands)

## User Commands
- [#] These permissions are for when using NEW permissions system
- [#] for the old permissions system see [Old User cmds](https://github.com/SkinsRestorer/SkinsRestorerX/wiki/cmds-%26-perms/#old-user-commands)

Command and aliases | Description | Permissions
----------------|--------------|-------
`/skin` | the main command | `skinsrestorer.command`  **¹**
`/skin <skin name>` | changes your skin | `skinsrestorer.command.set`  **¹**
`/skins` | open the skinsmenu | `skinsrestorer.command.gui`
`/skin clear` | reset your skin | `skinsrestorer.command.clear`  **¹**
`/skin update` | updates your set skin | `skinsrestorer.command.update`  **¹**
PERM | bypass the skinscooldown config | `skinsrestorer.bypasscooldown`

¹ = OR when SKINWITHOUTPERM= True

skin clear integrates with Defaultskins! read more here [wip]

## Admin Commands
- [#] These permissions are for when using NEW permissions system
- [#] for the old permissions system see [Old Admin cmds](https://github.com/SkinsRestorer/SkinsRestorerX/wiki/cmds-%26-perms/#old-admin-commands)
- [!] /sr reload ONLY works for some config options, mysql for example needs a FULL RESTART to apply


Command and aliases | Description | Permissions
----------------|--------------|-------
`/sr` | shows the admin command | `skinsrestorer.admincommand`
`/sr status` | test the mojang api | `skinsrestorer.admincommand.status`
`/sr set <player> <skin>` | set's a player skin | `skinsrestorer.command.set.other`
`/sr update <player>` | update's a player skin | `skinsrestorer.command.update.other`
`/sr clear <player> <skin>` | clear's a player skin | `skinsrestorer.command.clear.other`
`/sr drop <skin>` | removes the <skin>.SKIN file | `skinsrestorer.admincommand.drop`
`/sr props <player>` | gives the skinprops of the current player | `skinsrestorer.admincommand.props`
`/sr reload` | reload config & Locale | `skinsrestorer.admincommand.props`
PERM | bypass the disabledskins list | `skinsrestorer.bypassdisabled`

## _OLD_ User Commands
[i] before 13.6 OR when using OLD permission system
**note that the skinsmenu and skincooldown bypass are not given on op**

if it says you have no permissions to acces these command make sure to read the **bungee install guide**

Command and aliases | Description | Permissions
----------------|--------------|-------
`/skin` | the main command | `skinsrestorer.playercmds` or `OP`
`/skin <skin name>` | changes your skin | `skinsrestorer.playercmds` or `OP`
`/skins` | open the skinsmenu | `skinsrestorer.playercmds.menu`
PERM | bypass the skinscooldown config | `skinsrestorer.bypasscooldown`

## _OLD_ Admin Commands
[i] before 13.6 OR when using OLD permission system

Command and aliases | Description | Permissions
----------------|--------------|-------
`/sr` | shows the admin command | `skinsrestorer.cmds` or `OP`
`/sr set <player> <skin>` | set's a player skin | `skinsrestorer.cmds` or `OP`
`/sr status` | test the mojang api | `skinsrestorer.cmds` or `OP`
`/sr drop <skin>` | removes the <skin>.SKIN file | `skinsrestorer.cmds` or `OP`
`/sr remove <player>` | removes the <player>.PLAYER file | `skinsrestorer.cmds` or `OP`
`/sr props <player>` | gives the skinprops of the current player | `skinsrestorer.cmds` or `OP`
PERM | bypass the disabledskins list | `skinsrestorer.bypassdisabled` or `OP`

## Config Commands
**note read config guide**

config commands have been removed on version 13.4

Command and aliases | Description | Permissions
----------------|--------------|-------
`/sr config` `/skinsrestorer config` | show config options | `skinsrestorer.cmds` or `OP`
`/sr reload` | reload and rebuilds the config | `skinsrestorer.cmds` or `OP`
`/sr skinwithoutperm <true/false>` | enable or disable /skin commands without needing perms **bukkit only** | `skinsrestorer.cmds` or `OP`
`/sr SkinExpiresAfter <number>` | set the skinsexpireafter config time **in minutes** read [guide](commands.md) for more info | `skinsrestorer.cmds` or `OP`
`/sr skinCooldown <number>` | set the skin change cooldown time **in seconds** | `skinsrestorer.cmds` or `OP`
`/sr defaultSkins <true/false>` | enabled or disable default skins read (configuring guide defaultskins) |  `skinsrestorer.cmds` or `OP`
`/sr defaultSkins add <skin>` | add a skin to the defaultskin list | `skinsrestorer.cmds` or `OP`
`/sr disabledSkins <true/false>` | block skins from /skin | `skinsrestorer.cmds` or `OP`
`/sr disabledSkins add <skin>` | add a skin to the disabledskin list | `skinsrestorer.cmds` or `OP`
`/sr updater <true/false>` | enable or disable update cheker | `skinsrestorer.cmds` or `OP`


don't use this command unless you want to disable it all
`/sr joinSkins <true/false>` | true => disable skins loading module on join |  `skinsrestorer.cmds` or `OP`
