## Creators notes
In here you can find everything you need for your first time installation of SkinsRestorer as well as the recommended way of doing so. If you are having issues or questions while installing feel free to ask questions on our [discord server](https://discord.gg/sAhVsyU).

### Table Of Contents
- [Requirements](#Requirements)
- [Installation](#Basic-Installation)
  - [Spigot/Bukkit](#installing-spigot)
  - [BungeeCord](#installing-Bungee)
  - [Sponge](#installing-Sponge)
- [Basic Setup](#Basic-Setup)
  - [Setup Spigot](#Setting-up-SR-for-Spigot)
  - [Setup BungeeCord](#Setting-up-SR-for-Bungee-with-Spigot)

## Requirements
To be able tho use SkinsRestorer on your server, little is needed:

* Java from at least version 8
* Internet connection through ports 80 (http) & 443 (https) & 53 (dns requests) (see [troubleshoot connection](https://github.com/SkinsRestorer/SkinsRestorerX/wiki/Troubleshoot#connection))
* Minecraft server versions and variants that we support [[check overview](https://github.com/SkinsRestorer/SkinsRestorerX/blob/master/README.md)]
  ^ Most Minecraft server hosting companies have all of this
 
## Basic Installation
In this section you can read how to set up our plugin SkinsRestorer your for Spigot server, BungeeCord network or even for Sponge server!
In here we only learn to implement the plugin, to set up OR Trouble shoot: WIP

#### Installing Spigot

1. Download the latest version from https://www.spigotmc.org/resources/skinsrestorer.2124/
2. Place the SkinsRestorer.jar in the ./plugins/ folder.
3. Restart the server. (Only use `/restart` or `/stop` Do NOT use `/reload`, As `/reload` will break SR!)[Plugman is also not supported]
4. Thats it! Our plugin should now show in /plugins folder

- [#] For information to setup / Configure the plugin: [NEXT STEP](#Setting-up-SR-for-Spigot)

### Installing Bungee

1. Download the latest version from https://www.spigotmc.org/resources/skinsrestorer.2124/
2. Place the SkinsRestorer.jar in ./plugins/ folders of **every spigot** server.
3. Place the plugin in ./plugins/ folder of every **BungeeCord** server.
4. Check & set on **every Spigot** server `spigot.yml` -> `bungeecord: true`
5. Restart (`/restart` or `/stop`) all servers
[Plugman or /reload are NOT supported, use /stop or /end]
6. BungeeCord now has SkinsRestorer installed with the integration of Spigot
7. You may now **Configure SkinsRestorer on Bungee** (BungeeCord plugins folder `/plugins/SkinsRestorer`)

- [#] For information to setup / Configure the plugin using Bungee: [NEXT STEP](#Setting-up-SR-for-Bungee-with-Spigot)

### Installing Sponge

1. Download the latest version from https://www.spigotmc.org/resources/skinsrestorer.2124/
2. Place the plugin in ./mods/ folder (where Sponge is located).
3. Restart the server.
4. That's it!

## Basic Setup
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

4. 

### Setting up SR for Spigot
wip

### Setting up SR for Bungee with spigot
wip
