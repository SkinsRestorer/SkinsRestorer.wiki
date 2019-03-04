[!] This doc is under highly construction [!]

## Table Of Contents
- [Basic Troubleshoot](#Basic-Troubleshoot)
  - [Spigot](#Basic-Spigot-Troubleshooting)
  - [Bungee](#Basic-Bungee-Troubleshooting)

- [Advanced troubleshooting](#advanced-troubleshoot)
  
     If skins wont download, see:
  - [connection](#connection)

## Basic Troubleshoot

### Basic Spigot Troubleshooting
- [!] Kindly check these stept below for asking support on discord!


1. Check the [Basic Instalation](https://github.com/SkinsRestorer/SkinsRestorerX/wiki/Installing-SkinsRestorer#basic-installation) steps and see if they are the same for your server

2. Remove your ./plugins/SkinsRestorer/plugin.yml & Messages.yml files

3. Update the plugin if needed! [<Spigot>](https://spigotmc.org/resources/skinsrestorer.2124/)

3. restart the server and see if this resolved your issue

- [#] still having issues?
      If you are a Basic server owner you can ask for support on our: [Discord](https://discord.me/skinsrestorer) or on [Our spigot](https://www.spigotmc.org/threads/skinsrestorer.37225/)
      For Advanced owners, feel free to check [Advanced Troubleshoot](#Advanced-Troubleshoot) for what else you can trouble shoot

### Basic Bungee Troubleshooting 

1. Check the [Basic Instalation](https://github.com/SkinsRestorer/SkinsRestorerX/wiki/Installing-SkinsRestorer#installing-Bungee) steps and see if they are the same for your server

2. IF you *did configure spigot* than *remove the SkinsRestorer config.yml*
   [SkinsRestorer should never make a config on spigot, if it does your spigot is not set to bungee mode!!]

3. Update the plugin if needed on bungee [<Spigot>](https://spigotmc.org/resources/skinsrestorer.2124/)

4. restart the server and see if this resolved your issue

- [#] still having issues?
      If you are a Basic server owner you can ask for support on our: [Discord](https://discord.me/skinsrestorer) or on [Our spigot](https://www.spigotmc.org/threads/skinsrestorer.37225/)
      For Advanced owners, feel free to check [Advanced Troubleshoot](#Advanced-Troubleshoot) for what else you can trouble shoot

## Advanced Troubleshoot

### Connection
If skins do not show up in your skins folder after running the command, this might be a indication that your server can not establish connection to the services we need.

Requirements for SkinsRestorer connection are:

https://api.mojang.com/ tcp port 443 80 53

https://sessionserver.mojang.com/ tcp port 443 80 53

If you are running the moost recent version of skinsrestorer you can do /sr status to see the status of your connection.

