# Info

### Table Of Contents
- [Config guide](#config-guide)
   
   =  [how to apply custom skin](#how-to-apply-custom-skin)
   
   =  [apply custom default skins](#apply-custom-default-skins)
    
- [Default Config](#default-config)


## Config Guide

We want skinsrestorer to be ease of use. thats why it there are little advanced config option.
the plugin should be able to run without config needed but if you feel like you need it then your at the right place here.

here are some little tips:

### how to apply custom skin

we get a lot of questions about how to apply a custom skin, lucky riflowth got you covered!

For small servers we have:
[Skinfile Generator]( https://riflowth.github.io/SkinFile-Generator/)

This web app  allows you to convert .png skin files to .skin files that are used by SkinsRestorer.
If you will use the web application, upload the skin files in directory where skin data is saved and rename the files to usernames that they belong to.
[[Click here for the Website]](https://riflowth.github.io/SkinFile-Generator/)  [[Click here for the source code]](https://github.com/riflowth/SkinFile-Generator)

If your are a **BIG server network and use bungee** we have a website with **authme intergration**:
"Skin System"
This web app allows your players to uploads .png skin files to the database that are used by SkinsRestorer to allow people can use their own skins without premium account!
[[Click here for the Github]](https://github.com/riflowth/SkinSystem/)

Alternative:
1. make sure the file and cape(optional) are online with a .png link
2. decode a skin to use the template (for example: [notch](https://sessionserver.mojang.com/session/minecraft/profile/069a79f444e94726a5befca90e38aaf5))
3. replace it with your skindata and make sure all info matches
4. encode it again with base64 and apply it to the matching .skin file
5. make sure you set the 3th line on 2524608000 (wich is year 2050) wich will avoid getting the skin invalid

### Apply custom default skins

if you want to apply a default skin for your server you can do the following:

1. set the skin on your own using /skin to load it in the database

2. set the defaultskins on true and add the desired skin

3. restart the or do "/sr reload"

done!

-----------------

## Default Config
the config file can be found on github: [[Click Here]](https://github.com/SkinsRestorer/SkinsRestorerX/blob/master/src/main/resources/config.yml)

here it is also for now:
```json
##############################
#  SkinsRestorer Config.yml  #
##############################

# If set to true, /skin can be used without a permission.
SkinWithoutPerm: false

# How long are the skins stored in database (in minutes)
SkinExpiresAfter: 1584

# Timeout for skin changing (set to 0 to disable)
SkinChangeCooldown: 30


# Set the language you will use - Files are located in /SkinsRestorer/languages directory
# You can add custom locale file by copying the english.yml, renaming the new file into your language and editing it
# Default: english - english.yml
Locale: english

# Enable or disable default skins
# If there is more than one, the plugin will choose a random one.
DefaultSkins:
  Enabled: false
  ApplyForPremium: false
  Names:
    - Steve

# Skins in this list will be disabled, so users can't set t
DisabledSkins:
  Enabled: false
  Names:
    - Steve

# Multi-Bungee support
# Enable this if you have issues with skins in multi-proxy environments
# (This is automatically enabled if you have RedisBungee)
MultiBungee:
  Enabled: false

# Settings for MySQL skin storage (recommended for big BungeeCord networks)
MySQL:
  Enabled: false
  Host: localhost
  Port: 3306
  Database: db
  Username: root
  Password: pass

# If you have your own proxies and don't want to use our own, fill this option
Proxies:
  Enabled: false
  List:
    # - 123.123.123.123:12345
    # - 123.123.123.123:12345
    # - 123.123.123.123:12345

# Enable or disable the updater.
Updater:
  Enabled: true

# Stop the process of setting a skin if the LoginEvent was canceled by an AntiBot plugin
NoSkinIfLoginCanceled: true
```