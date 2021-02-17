[WARNING] IF you are using bungeecord, you must configure locals on bungeecord side.

[WARNING] use [https://skinsrestorer.net/unicode](https://skinsrestorer.net/unicode) to convert `command-messages.properties` to the right enocode!
### Table Of Contents

Community translation:
- [Download your langue](#downloading-your-langue)
- [How to Contribute](#how-to-Contribute)

Customization info: 
- [Help messages](#help-messages)
- [Permissions messages](#permissions-messages)
- [Success Messages](#success-messages)
- [Other useful messages](#other-useful-messages)
- [ERROR messages](#error-messages)
- [Prefix](#prefix)
- [Skins gui](#skins-gui)
- [old help](#old-help)

Default values:
- [Messages.yml](#messagesyml)
- [Command-messages.properties](#command-messagesproperties)

## Community translation 

### Downloading your langue
In order to download the community translation, go to our translation branch: [[__link__]](https://github.com/SkinsRestorer/SkinsRestorerX/tree/l10n_master/src/main/resources).

There you will find the ACF & locale translation.
Please note that the messages.yml does not match the locale yet. you would need copy and paste each line.

Translations are in the process so expect improvements soon! 

### How to Contribute
We have our own Crowdin page: [[__link__]](https://crowdin.com/project/SkinsRestorer) were you can contribute.

When applying make sure to include your discord + discord id (#0000) so we can verify that your on our discord. 

If a langue is missing, you can contact support on our discord.

# Customization info
If you do not like the default translations, you can customize it to your own liking. 
In this section, you can find a overview of the locate and info on when which locale is triggered.


## help messages

In this section we will explain how you can change the help messages. 

[!] A RESTART IS __REQUIRED__ [!]

***

![](https://i.imgur.com/3AlhV5D.png)

`plugins/SkinsRestorer/messages.yml` First 10 lines are the `{description}` of the `acf-core.help_format`
```yml
HELP_SKIN_CLEAR: Clears your skin.
HELP_SKIN_CLEAR_OTHER: Clears the skin of another player.
HELP_SKIN_UPDATE: Updates your skin.
HELP_SKIN_UPDATE_OTHER: Updates the skin of another player.
HELP_SKIN_SET: Sets your skin.
HELP_SKIN_SET_OTHER: Sets the skin of another player.
HELP_SR_RELOAD: Reloads the configuration file.
HELP_SR_STATUS: Checks needed API services for this plugin to work.
HELP_SR_DROP: Drops the players skin data.
HELP_SR_PROPS: Displays the players actual skin as properties. to do this.'
```

***
command-messages.properties:

![](https://i.imgur.com/DUnadqC.png)

This is how the format looks like. as you can see, `acf-core.help_header` & `acf-core.help_format` are used with the `/skin`

![](https://i.imgur.com/hqUxnY6.png)

When performing a wrong command, this is how it will tell you:
1. warning: `acf-core.no_command_matched_search`
2. search command matching: `acf-core.help_search_header`
3. matching commands in `acf-core.help_format` format
```
acf-core.no_command_matched_search = &e[&2SkinsRestorer&e] &4Error&8: &cnot such command&4: <c2>{search}</c2>.
acf-core.help_page_information = - Showing page <c2>{page}</c2> of <c2>{totalpages}</c2> (<c3>{results}</c3> results).
acf-core.help_no_results = &e[&2SkinsRestorer&e] &4Error&8: &cNo more results&4.
acf-core.help_header = &3[&2&lSkinsRestorer&r&3] &7- &bShowing help for &a{commandprefix}{command}&7.
acf-core.help_format = &2  &2{command} &a{parameters} &7{separator}&7 &f{description}
acf-core.help_detailed_header = &3[&2&lSkinsRestorer&r&3] &7- <c1>Showing info for </c1><c2>{commandprefix}{command}</c2>
acf-core.help_detailed_command_format = <c1>{command}</c1> <c2>{parameters}</c2> <c3>{separator} {description}</c3>
acf-core.help_detailed_parameter_format = <c2>{name}</c2>: <c3>{description}</c3>
acf-core.help_search_header = &3[&2&lSkinsRestorer&r&3] &7- &bCommands matching <c2>{commandprefix}{command} {search}</c2>
```

## permissions messages

```yml
PLAYER_HAS_NO_PERMISSION_SKIN: '&4Error&8: &cYou don''t have permission to set this
  skin.'
PLAYER_HAS_NO_PERMISSION_URL: '&4Error&8: &cYou don''t have permission to set skins
  by URL.'
```
&
```
acf-core.permission_denied = &3[&2&lSkinsRestorer&r&3] &cI'm sorry, but you do not have permission to perform this command.

```
## Success messages

SkinsRestorer has Difrent Success messages when using different commands

User:
Command and aliases | Description | Locale
----------------|--------------|-------
`/skin <skin>` | Your skin has been changed | `SKIN_CHANGE_SUCCESS`
`/skin set <player>` | You set %player's skin | `ADMIN_SET_SKIN`
`/skin clear` | clearing your skin successfully | `SKIN_CLEAR_SUCCESS`
`/skin update` | Your skin has been updated | `SUCCESS_UPDATING_SKIN`

Admin:
Command and aliases | Description | Locale
----------------|--------------|-------
`/skin clear <player>` | clearing a player skin successfully | `SKIN_CLEAR_ISSUER`
`/skin update <player>` | Skin updated for player | `SUCCESS_UPDATING_SKIN_OTHER`
`/sr drop <player>` | dropped skindata successfully | `SKIN_DATA_DROPPED`
`/sr set <player> <skin>` | you set %p skin | `ADMIN_SET_SKIN`
`/sr drop <player>` | skin data for %p dropped | `SKIN_DATA_DROPPED`

## other useful messages

```yml
NOT_PREMIUM: '&e[&2SkinsRestorer&e] &4Error&8: &cPremium player with that name does
  not exist.'
SKIN_COOLDOWN_NEW: '&e[&2SkinsRestorer&e] &4Error&8: &cYou can change your skin again
  in &e%s &cseconds.'
WAIT_A_MINUTE: '&e[&2SkinsRestorer&e] &4Error&8: &cPlease wait a minute before requesting
  that skin again. (Rate Limited)'
```

## ERROR messages

In this section we list a overview of the error messages.

|          Locale         |                          occurrence/ trigger                         |           message description           |
|:-----------------------:|----------------------------------------------------------------------|-----------------------------------------|
| `SKIN_DISABLED`         | when %p set config.DisabledSkins                                     | skin is disabled                        |
| `INVALID_PLAYER`        | when %skin is to small, nonexistent or bad link                      | %skin is not a valid username or URL. |
| `ERROR_UPDATING_URL`    | when %p does /skin update while having custom (url) skin             | You can't update custom url skins       |
| `ERROR_INVALID_URLSKIN` | when player use url that does not point to a valid skin (skin image) | Invalid skin url or format              |
| `ERROR_MS_FULL`         | When the api for custom url skins has timed out / offline            | API timed out while uploading skin      |
| `ERROR_MS_GENERIC`      | The error from our api that we send to the player                    | MS Error: %error                        |
| `GENERIC_ERROR`         | unused (might change in the future)                                  | An error occurred while requesting skin |
| `ERROR_NO_SKIN`         | setting the skin of Mojang account that has no skin                  | his player has no skin set              |
| `ALT_API_FAILED`        | When the alternative back-up api also fails                          | Skin Data API is overloaded             |
| `MS_API_FAILED`         |                                                                      |                                         |
| `NO_SKIN_DATA`          |                                                                      |                                         |


## Prefix

The prefix (`messages.yml` `PREFIX`) is turned on by default. And can be disabled in SkinsRestorer folder `Config.yml` -> `DisablePrefix: false`

The default value is `&e[&2SkinsRestorer&e] `
Keep in mind how it ends with a __white space__ "` `" at the end. Depending on your punctuation preferences you can change this also.


## skins (gui)

Some lines for the skins menu can be found in the `messages.yml`.
Below is a list with those lines:
Description | line txt | Locale
----------------|--------------|-------
Message after performing /skins | Opening the skins menu | `MENU_OPEN`
Inventory title | Skins menu - page %page | `SKINSMENU_TITLE_NEW`
When hovering on the right panel | » Next Page » | `NEXT_PAGE`
When hovering on the left panel | « Previous Page « | `PREVIOUS_PAGE`
When hovering the center red | Remove Skin | `REMOVE_SKIN`
hovering on a skull / skin | Click to select this skin | `SELECT_SKIN`


### Old Help

If you set `UseOldSkinHelp: true` you are able to use the pre 13.6 help system in `messages.yml` -> HELP_PLAYER 

wip



# messages.yml
```yml
PREFIX: '&e[&2SkinsRestorer&e] '
HELP_SKIN_CLEAR: Clears your skin.
HELP_SKIN_CLEAR_OTHER: Clears the skin of another player.
HELP_SKIN_UPDATE: Updates your skin.
HELP_SKIN_UPDATE_OTHER: Updates the skin of another player.
HELP_SKIN_SET: Sets your skin.
HELP_SKIN_SET_OTHER: Sets the skin of another player.
HELP_SR_RELOAD: Reloads the configuration file.
HELP_SR_STATUS: Checks plugin needed API services
HELP_SR_DROP: Drops the players skin data.
HELP_SR_PROPS: Displays the players current skin as properties.
PLAYER_HAS_NO_PERMISSION_SKIN: '&4Error&8: &cYou don''t have permission to set this
  skin.'
PLAYER_HAS_NO_PERMISSION_URL: '&4Error&8: &cYou don''t have permission to set skins
  by URL.'
SKIN_DISABLED: '&4Error&8: &cThis skin is disabled by an administrator.'
NOT_PREMIUM: '&4Error&8: &cPremium player with that name does not exist.'
INVALID_PLAYER: '&4Error&8: &c%player is not a valid username or URL.'
SKIN_COOLDOWN: '&4Error&8: &cYou can change your skin again in &e%s &cseconds.'
SKIN_CHANGE_SUCCESS: '&2Your skin has been changed.'
SKIN_CLEAR_SUCCESS: '&2Your skin has been cleared.'
SKIN_CLEAR_ISSUER: '&2Skin cleared for player %player.'
MS_UPDATING_SKIN: '&2Uploading skin, please wait...(This may take up some time)'
SUCCESS_UPDATING_SKIN: '&2Your skin has been updated.'
SUCCESS_UPDATING_SKIN_OTHER: '&2Skin updated for player %player.'
ERROR_UPDATING_SKIN: '&4Error&8: &cAn error occurred while updating your skin. Please
  try again later!'
ERROR_UPDATING_URL: "&4Error&8: &cYou can't update custom url skins! \n&cRequest again\
  \ using /skin url"
ERROR_INVALID_URLSKIN: "&4Error&8: &cInvalid skin url or format, \n&cTry uploading\
  \ your skin to imgur and right click 'copy image address' \n&cFor guide see: &c&oskinsrestorer.net/skinurl"
ERROR_MS_FULL: '&4MS Error&8: &cAPI timed out while uploading your &cskin. Please
  try again later. (MineSkin)'
ERROR_MS_GENERIC: '&4MS Error&8: &c%error%'
GENERIC_ERROR: '&4Error&8: &cAn error occurred while requesting skin data, please
  try again later!'
WAIT_A_MINUTE: '&4Error&8: &cPlease wait a minute before requesting that skin again.
  (Rate Limited)'
ERROR_NO_SKIN: '&4Error&8: &cThis player has no skin set.'
SKINSMENU_OPEN: '&2Opening the skins menu...'
SKINSMENU_TITLE_NEW: '&9Skins Menu - Page %page'
SKINSMENU_NEXT_PAGE: '&a&l»&7 Next Page&a&l »'
SKINSMENU_PREVIOUS_PAGE: '&e&l«&7 Previous Page&e&l «'
SKINSMENU_REMOVE_SKIN: '&c&l[ &7Remove Skin&c&l ]'
SKINSMENU_SELECT_SKIN: '&2Click to select this skin'
ADMIN_SET_SKIN: '&2You set %player''s skin.'
SKIN_DATA_DROPPED: '&2Skin data for player %player dropped.'
STATUS_OK: '&2Mojang API connection successful!'
ALT_API_FAILED: '&4Error&8: &cSkin Data API is overloaded, please try again later!'
MS_API_FAILED: '&4Error&8: &cMineSkin API is overloaded, please try again later!'
NO_SKIN_DATA: '&4Error&8: &cNo skin data acquired! Does this player have a skin?'
RELOAD: '&2Config and Locale has been reloaded!'
OUTDATED: "&4You are running an outdated version of SkinsRestorer!\n&cPlease update\
  \ to the latest version on Spigot: \n&ehttps://www.spigotmc.org/resources/skinsrestorer.2124/"
SR_LINE: '&7&m----------------------------------------'
HELP_PLAYER: |2-
    &2&lSkinsRestorer &7- &f&lv%ver%
     &2/skin <skinname> &7-&f Changes your skin.
      &2/skin update &7-&f Updates your skin.
      &2/skin clear &7-&f Clears your skin.
```

#  command-messages.properties

```
##############################
#  SkinsRestorer help msg    #
#  Generated on 13.6         #
##############################
#
# We from SRTeam thank you for using our plugin!
#
# For more information about messages        -> https://github.com/SkinsRestorer/SkinsRestorerX/wiki/Locale-and-Translations/
# For Advanced help or other go to our Discord: https://discord.me/SkinsRestorer/
#
# [Warning!] all non Windows-1252 should be in unicode! (China, Perzisch, russian)  use https://skinsrestorer.net/unicode for command-messages.properties & messages.yml
acf-core.permission_denied = &3[&2&lSkinsRestorer&r&3] &cI'm sorry, but you do not have permission to perform this command.
acf-core.error_generic_logged = &e[&2SkinsRestorer&e] &4An error occurred. This problem has been logged. Sorry for the inconvenience.
acf-core.unknown_command = Unknown Command, please type <c2>/skin</c2>
acf-core.invalid_syntax = Usage: <c2>{command}</c2> <c3>{syntax}</c3>
acf-core.error_prefix = Error: {message}
acf-core.error_performing_command = I'm sorry, but there was an error performing this command.
acf-core.info_message = {message}
acf-core.please_specify_one_of = &e[&2SkinsRestorer&e] &4Error&8: &cPlease specify one of (<c2>{valid}</c2>).
acf-core.not_allowed_on_console = [SkinsRestorer] Error: Console may not execute this command.
acf-core.could_not_find_player = &e[&2SkinsRestorer&e] &4Error&8: &cCould not find a player by the name&4: <c2>{search}</c2>
acf-core.no_command_matched_search = &e[&2SkinsRestorer&e] &4Error&8: &cno such command&4: <c2>{search}</c2>.
acf-core.help_page_information = - Showing page <c2>{page}</c2> of <c2>{totalpages}</c2> (<c3>{results}</c3> results).
acf-core.help_no_results = &e[&2SkinsRestorer&e] &4Error&8: &cNo more results&4.
acf-core.help_header = &3[&2&lSkinsRestorer&r&3] &7- &bShowing help for &a{commandprefix}{command}&7.
acf-core.help_format = &2  &2{command} &a{parameters} &7{separator}&7 &f{description}
acf-core.help_detailed_header = &3[&2&lSkinsRestorer&r&3] &7- <c1>Showing info for </c1><c2>{commandprefix}{command}</c2>
acf-core.help_detailed_command_format = <c1>{command}</c1> <c2>{parameters}</c2> <c3>{separator} {description}</c3>
acf-core.help_detailed_parameter_format = <c2>{name}</c2>: <c3>{description}</c3>
acf-core.help_search_header = &3[&2&lSkinsRestorer&r&3] &7- &bCommands matching <c2>{commandprefix}{command} {search}</c2>
acf-minecraft.username_too_short = Error: Username too short, must be at least three characters.
acf-minecraft.is_not_a_valid_name = Error: <c2>{name}</c2> is not a valid username.
acf-minecraft.multiple_players_match = &e[&2SkinsRestorer&e] &4Error&8: &cMultiple players matched <c2>{search}</c2> <c3>({all})</c3>&c, please be more specific.
acf-minecraft.no_player_found_server = &e[&2SkinsRestorer&e] &4Error&8: &cNo player matching <c2>{search}</c2> is connected to this server.
acf-minecraft.no_player_found_offline = &e[&2SkinsRestorer&e] &4Error&8: &cNo player matching <c2>{search}</c2> could be found.
acf-minecraft.no_player_found = &e[&2SkinsRestorer&e] &4Error&8: &cNo player matching <c2>{search}</c2> could be found.
```
