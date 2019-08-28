# Info

### Table Of Contents
- [Config guide](#config-guide)
   
   -  [Who can change skins?](#who-can-change-skins)

   -  [Default skins?](#default-skins)

   -  [Which skin can players set?](#which-skin-can-players-set)

- [Default Config](#default-config)


## Config Guide

We want skinsrestorer to be ease of use. thats why it there are little advanced config option.
the plugin should be able to run without config needed but if you feel like you need it then your at the right place here.

here are some little tips:

# Who can change skins?
With skinsrestorer, players have the ability to use /skin <skin> to change there look. Who should be able to do this?

[ [Everyone](#everyone) / [Special rank](#spcial-ranks) / [No one](#no-one)]

***


#### Everyone:
If you wish to allow all your players to change there skin you are not required to change configuration. Make sure that in your configuration `SkinWithoutPerm` is set to `true`. 

You can go to the [Next Step](#default-skins)

#### Spcial ranks:
If you want a special rank for only players to allowed to change skins, here is what you need to do:

Step **1**: go to SkinsRestorer config.yml and set `SkinWithoutPerm: false`

Step **2**: Give the desired rank the following permissions:

**[!]** IF you are using Bungeecord, set permissions on bungeecord side **[!]**

```
- skinsrestorer.command
    - skinsrestorer.command.set
    - skinsrestorer.command.clear
    - skinsrestorer.command.update 
```
Thats it! When adding players to the special rank they should be able to perform those 3 commands. You can now go to the [Next Step](#default-skins)

#### No one
If you don't want your players to be able to perform commands you can simpaly disable the permissions on default:

go to SkinsRestorer config.yml and set `SkinWithoutPerm: false`

That's it! You can now go to the [Next Step](#default-skins)

# Default skins
Do You hate it when your server fill's up with steve / alex skins? or you want all your players to have the same skin?

[ [No Defaultskins](#dont-want-default-defined-skins) / [Only when no skin](#only-when-they-have-no-skin) / [Everyone](#all-players)]

***

#### Don't want default defined skins
oh, thats sad to hear, you can go to the [wip]

#### Only when they have no skin
With Default skins you can select the option to not set a default skin for players with a premium name. Here are the following steps:

Step **1**: go to SkinsRestorer config.yml and set the following configuration:
```
DefaultSkins:
  Enabled: true
  ApplyForPremium: false
```
Step **2**: Define the default skins. You can set multiple default skins, sadly custom skins from SkinFileGenerator will not work (is worked on). The default skins will be given out random if you did fill in more than 1 skin. you can do this as followed:
```
DefaultSkins:
  Enabled: true
  ApplyForPremium: false
  Names:
    - Skin1
    - Skin2
    - Skin3
```

Step **3**: Save the config & restart your server. 

#### All players

*Same as above but now we turn *`ApplyForPremium: true`* so:*

Step **1**: go to SkinsRestorer config.yml and set the following configuration:
```
DefaultSkins:
  Enabled: true
  ApplyForPremium: true
```
Step **2**: Define the default skins. You can set multiple default skins, sadly custom skins from SkinFileGenerator will not work (is worked on). The default skins will be given out random if you did fill in more than 1 skin. you can do this as followed:
```
DefaultSkins:
  Enabled: true
  ApplyForPremium: true
  Names:
    - Skin1
    - Skin2
    - Skin3
```

Step **3**: Save the config & restart your server. 

# Which skin can players set?

[ [Custom skins](#Custom-skins) / [All skins](#All-skins) / [Disallow some skins](#Disallow-some-skins) / [Only there own skin](#Only-there-own-skin) / [NO SKIN](#NO-SKIN) ]

***

#### Custom skins

wip skinsrestorer.command.set.url

#### All skins

wip (basic perms here)

#### Disallow some skins

wip (disabled skin config + bypass)

#### Only there own skin

#### NO SKIN


In this Module we will show you the basics of using SkinsRestorer in your server, we will talk about the different futures SkinsRestorer can provide for your server.

1. Configure the `/plugins/SkinsRestorer/config.yml` file the way you like.

Each server has its own preference, there are a lot of different configuration options that you can try out.

2. Custom messages

Make SkinsRestorer look like its part of your own server with messages.yml, where you can even use color codes as well as a desired prefix. 

3. Get rid of Steve

With the usage of Default Skins future you can get rid of those noxius Steve skins, long live SkinsRestorer!
You can do that by adding a new line and typing in the username of the premium account's skin you want to use. If you use multiple default skins, a random skin from that list will be picked for every new player.
```
DisabledSkins:
  Enabled: true
  Names:
  - aljaxus
  - mclive
``` 



-----------------

## Default Config
the config file can be found on github: [[Click Here]](https://github.com/SkinsRestorer/SkinsRestorerX/blob/master/src/main/resources/config.yml)

here it is also for now:
```json
##############################
#  SkinsRestorer Config.yml  #
#  Generated on 13.6         #
##############################
#
# We from SRTeam thank you for using our plugin!
# If you are confused or need help chek out the wiki: https://github.com/SkinsRestorer/SkinsRestorerX/wiki/
# not working or get error?? -> Discord: https://discord.me/SkinsRestorer/

# If true, players can change skins without permission.
SkinWithoutPerm: true

# How long are the skins stored in database (in minutes)
SkinExpiresAfter: 1584

# Timeout for changing skins (set to 0 to disable)
SkinChangeCooldown: 30

# Set the language you will use - Files are located in /SkinsRestorer/languages directory
# You can add custom locale file by copying the english.yml, renaming the new file into your language and editing it
# Default: english - english.yml
Locale: english

# The new Permissions System information can be foud on our wiki here:
# https://github.com/SkinsRestorer/SkinsRestorerX/wiki/cmds-&-perms
Permissions:
  NewPermissions: true
  
# Allows the usage of per skin perm. example: skinsrestorer.skin.notch OR skinsrestorer.skin.xknat
# !~ requires  NewPermissions: true 
PerSkinPermissions: false

# Enable or disable default skins
# If there is more than one, the plugin will choose a random one.
DefaultSkins:
  Enabled: false
  ApplyForPremium: false
  Names:
    - xknat

# Skins in this list will be disabled, so users can't set t
DisabledSkins:
  Enabled: false
  Names:
    - Steve
    - Owner

# Multi-Bungee support
# Enable this if you have issues with skins in multi-proxy environments
# If your using bungee and you have the plugin in all spigot servers and it still does not work, turn this on.
# (This is automatically enabled if you have RedisBungee)
MultiBungee:
  Enabled: false

# Settings for MySQL skin storage (recommended for big BungeeCord networks)
# !~ IF YOU USE BUNGEE, DO NOT mysql Spigot ~!
MySQL:
  Enabled: false
  Host: localhost
  Port: 3306
  Database: db
  Username: root
  Password: pass
  SkinTable: 'Skins'
  PlayerTable: 'Players'

# <!! Warning !!>
# Enabling this will stop SkinsRestorer to change skins on join.
DisableOnJoinSkins: false

# Enable or disable the updater.
Updater:
  Enabled: true

# Stop the process of setting a skin if the LoginEvent was canceled by an AntiBot plugin
NoSkinIfLoginCanceled: true

#end 

# Usefull Links #
# Website: https://skinsrestorer.net/
# Wiki https://github.com/SkinsRestorer/SkinsRestorerX/wiki/
# spigot: https://www.spigotmc.org/resources/skinsrestorer.2124/
# github: https://github.com/SkinsRestorer/SkinsRestorerX/
# discord: https://discord.me/SkinsRestorer/
```

(todo:)
- Default skins