here are skinsrestorer commands.

## Table Of Contents
13.6 or above:
- [New Commands](#new-136-commands)
- [list of perms](#newpermlist)

13.5.3 & below:
- [Old User cmds](#old-user-commands)
- [Old Admin cmds](#old-admin-commands)

- [Old Config cmds (Before v13.4)](#Config-Commands)

## New 13.6 Commands

Below is a list with commands and permissions. For each permission you need to have the parent permission. so for example:

If you wish to give a player "`skinsrestorer.command.set.other`" make sure you did also give BOTH `skinsrestorer.command.set` permission and the main "`skinsrestorer.command`" permission
 
- [!] Command not working? Read [installation](https://github.com/SkinsRestorer/SkinsRestorerX/wiki/Installing-SkinsRestorer)
- [#] These permissions are for when using new **13.6+** cmds & permissions system. For the old permissions system see [Old User cmds](#old-user-commands)
- [!] Don't use wildcards `"*"` for permissions! It wont work!
- [!] Only works with `NewPermissions: true` (if false see old perms!)


#### Player commands
Command and aliases | Description | Permissions
----------------|--------------|-------
`/skin` | the main command | `skinsrestorer.command`  **¹**
`/skin <skin name>` | changes your skin | `skinsrestorer.command.set`  **¹**
`/skin <URL>` | Allow players to set a .png skin | `skinsrestorer.command.set.url`
`/skin set <player> <skin>` | set's a **player** skin | `skinsrestorer.command.set.other`
`/skins` | open the skinsmenu | `skinsrestorer.command.gui`
`/skin clear` | reset your skin | `skinsrestorer.command.clear`  **¹**
`/skin clear <player> <skin>` | clear's a **player** skin | `skinsrestorer.command.clear.other`
`/skin update` | updates your set skin | `skinsrestorer.command.update`  **¹**
`/skin update <player>` | update's a **player** skin | `skinsrestorer.command.update.other`
PERM | bypass the skinscooldown config | `skinsrestorer.bypasscooldown`
PERM | bypass the disabledskins list | `skinsrestorer.bypassdisabled`

¹ = OR when SKINWITHOUTPERM= True

- [!] /sr reload ONLY works for some config options, mysql for example needs a FULL RESTART to apply

#### Admin commands

Command and aliases | Description | Permissions
----------------|--------------|-------
`/sr` | shows the admin command | `skinsrestorer.admincommand`
`/sr status` | test the mojang api | `skinsrestorer.admincommand.status`
`/skin drop <player\|skin> <target>` | removes the .SKIN OR .player file | `skinsrestorer.admincommand.drop`
`/sr props <player>` | gives the skinprops of the player | `skinsrestorer.admincommand.props`
`/sr reload` | reload config & Locale | `skinsrestorer.admincommand.reload`

#### Per skin perms
Own skin = skinsrestorer.ownskin

skin = skinsrestorer.skin.<name> 

(example: skinsrestorer.skin.xknat)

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
`/sr set <player> <skin>` | set's a player skin | `skinsrestorer.cmds` or `OP` **&** `skinsrestorer.playercmds`
`/sr status` | test the mojang api | `skinsrestorer.cmds` or `OP`
`/sr drop <skin>` | removes the <skin>.SKIN file | `skinsrestorer.cmds` or `OP` **&** `skinsrestorer.playercmds`
`/sr remove <player>` | removes the <player>.PLAYER file | `skinsrestorer.cmds` or `OP` **&** `skinsrestorer.playercmds`
`/sr props <player>` | gives the skinprops of the current player | `skinsrestorer.cmds` or `OP`
PERM | bypass the disabledskins list | `skinsrestorer.bypassdisabled` or `OP`

## Config Commands

**config commands have been removed on version 13.4**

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

# newpermlist

Here is a list to give you a visual indication of the perms we have, for the list of command see [New Commands](#new-136-commands)

The perms can be found on [CommandReplacements.java](https://github.com/SkinsRestorer/SkinsRestorerX/blob/master/src/main/java/skinsrestorer/shared/utils/CommandReplacements.java)

- [!] make sure you have the upper class permission when giving a sub or all when using a addition
example:
```
  - main
    - sub
    - sub
      - Addition 
```
```
  - skinsrestorer.command
    - skinsrestorer.command.gui
    - skinsrestorer.command.set
      - skinsrestorer.command.set.url
      - skinsrestorer.command.set.other
    - skinsrestorer.command.clear
      - skinsrestorer.command.clear.other
    - skinsrestorer.command.update
      - skinsrestorer.command.update.other
```
```
  - skinsrestorer.admincommand
    - skinsrestorer.admincommand.status
    - skinsrestorer.admincommand.drop
    - skinsrestorer.admincommand.props
    - skinsrestorer.admincommand.props
    - skinsrestorer.bypasscooldown
    - skinsrestorer.bypassdisabled
```