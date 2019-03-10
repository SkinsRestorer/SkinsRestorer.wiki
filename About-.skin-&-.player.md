wip

## Why does SR need .skin file

SkinsRestorer need the .skin file to make sure that we have a cached version of the skin on your server, the .skin file contains the same output as that mojang would send to your server when you are in online mode.
We put the information in a file for you so it feels more like you are in command of the skins and the content.

## How to decode .skin file

The output of the mojang session server is in Base64 (more info here: <WIP>)
You can use a base64 decode on the first line for the information about the skin:
[[https://www.base64decode.org/live](https://www.base64decode.org/live)]

The output should look like this: 
`{"timestamp":1552224010185,"profileId":"069a79f444e94726a5befca90e38aaf5","profileName":"Notch","signatureRequired":true,"textures":{"SKIN":{"url":"http://textures.minecraft.net/texture/292009a4925b58f02c77dadc3ecef07ea4c7472f64e0fdc32ce5522489362680"}}}`

1. `timestamp` -> shows the date in epochtime [see https://www.epochconverter.com/]
2. `profileId` -> The unique player mojang id [see https://api.mojang.com/user/profiles/_**<ID>**_/names ]
3. `profileName` -> shows the player name (does not have to match the .skin name)
4. `signatureRequired` -> this **MUST** be true (as we need signed ones.)
5. `url` -> the skin data

## How we request the .skin file

We use multiple api's to request the skin. before we can request the skin we need the player UUID:

Mojang:
- https://api.mojang.com/users/profiles/minecraft/**<playerName>**

after we gain the uuid we can use it to request a unsigned skin:

Mojang:
- https://sessionserver.mojang.com/session/minecraft/profile/**<ID>**?unsigned=false


