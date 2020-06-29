## Creators notes
In here you can find everything you need for your first time installation of SkinsRestorer as well as the recommended way of doing so. If you are having issues or questions while installing feel free to ask questions on our [discord server](https://discord.gg/sAhVsyU).

### Table of Contents
- [Requirements](#Requirements)
- [Installation](#Basic-Installation)
  - [Spigot/Bukkit](#installing-spigot)
  - [BungeeCord](#installing-Bungee)
  - [SpongeVanilla](#installing-Sponge)
- [Basic Setup](#Basic-Setup)
  - [Setup Spigot](#Setting-up-SR-for-Spigot)
  - [Setup BungeeCord](#Setting-up-SR-for-Bungee-with-Spigot)

## Requirements
To be able tho use SkinsRestorer on your server, little is needed:

(note: Most Minecraft server hosting companies have all of this)


* Java from at least version 8
* Internet connection through ports 80 (http) & 443 (https) & 53 (dns requests) (see [troubleshoot connection](https://github.com/SkinsRestorer/SkinsRestorerX/wiki/Troubleshoot#connection))
* Minecraft server versions and variants that we support [[check overview](https://github.com/SkinsRestorer/SkinsRestorerX/blob/master/README.md)]
  

 
## Basic Installation
In this section you can read how to set up our plugin SkinsRestorer your for Spigot server, BungeeCord network or even for Sponge server!
In here we only learn to implement the plugin, to set up OR Trouble shoot: WIP

#### Installing Spigot

1. Download the latest version from https://www.spigotmc.org/resources/skinsrestorer.2124/
2. Place the SkinsRestorer.jar in the ./plugins/ folder.
3. Restart the server. (Only use `/restart` or `/stop` Do NOT use `/reload`, As `/reload` will break SR!)[Plugman is also not supported]
4. Thats it! Our plugin should now show in /plugins folder

- [#] For information to setup / Configure the plugin: [[Config Guide](https://github.com/SkinsRestorer/SkinsRestorerX/wiki/Configuration#config-guide)]

### Installing Bungee

1. Download the latest version from https://www.spigotmc.org/resources/skinsrestorer.2124/
2. Place the SkinsRestorer.jar in ./plugins/ folders of **every spigot** server.
3. Place the plugin in ./plugins/ folder of every **BungeeCord** server.
4. Check & set on **every Spigot** server `spigot.yml` -> `bungeecord: true`
5. Restart (`/restart` or `/stop`) all servers
[Plugman or /reload are NOT supported, use /stop or /end]
6. BungeeCord now has SkinsRestorer installed with the integration of Spigot
7. You may now **Configure SkinsRestorer on Bungee** (BungeeCord plugins folder `/plugins/SkinsRestorer`)

- [#] For information to setup / Configure the plugin using Bungee: [[Config Guide](https://github.com/SkinsRestorer/SkinsRestorerX/wiki/Configuration#config-guide)]

### Installing SpongeVanilla (NOT SpongeForge)

1. Download the latest version from https://www.spigotmc.org/resources/skinsrestorer.2124/
2. Place the plugin in ./mods/ folder (where Sponge is located).
3. Restart the server.
4. That's it!

## Advanced Installation

### Securing Bungee Networks
coming soon.