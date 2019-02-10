### Table Of Contents
- [Introduction](#Introduction)
   
   =  [how to apply custom skin](#how-to-apply-custom-skin)
   
   =  [apply custom default skins](#apply-custom-default-skins)
    
- [Default Config](#default-config)

### Introduction
Because SkinsRestorer does not have a public api, We have a Development proving 2 simple tools for uploading custom png files to SkinsRestorer! 

### how to Generate custom skin

#### Skinfile Generator
we get a lot of questions about how to apply a custom skin, lucky riflowth got you covered!

For small servers we have:
[Skinfile Generator]( https://riflowth.github.io/SkinFile-Generator/)

This web app  allows you to convert .png skin files to .skin files that are used by SkinsRestorer.
If you will use the web application, upload the skin files in directory where skin data is saved and rename the files to usernames that they belong to.
[[Click here for the Website]](https://riflowth.github.io/SkinFile-Generator/)  [[Click here for the source code]](https://github.com/riflowth/SkinFile-Generator)

### Skin System
If your are a **BIG server network and use bungee** we have a website with **authme intergration**:
- [!] Requires MYSQL

"Skin System"
This web app allows your players to uploads .png skin files to the database that are used by SkinsRestorer to allow people can use their own skins without premium account!
[[Click here for the Github]](https://github.com/riflowth/SkinSystem/)

#### Manual Generating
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