The latest 1.20.2 server versions no longer support the old head texture. Now, head textures need to be from an actual minecraft user skin. Majang now stores all skins that a player ever had set. Mojang only allows textures from their texture server. This mainly affects GUI menus. It is recommended to update custom heads to the new skin URL's below, in order to avoid warnings printed to the console.

# New custom Heads
1. You can find custom head textures at: https://minecraft-heads.com/custom-heads
2. Then copy the Minecraft-URL ID:\
![](https://i.imgur.com/szoALmH.png)
3. Add the copied value to the item by setting `material` to `skin:<the copied value>`
````
        management:
          lore:
          - '&8✖ &7Toggle administratoral flags like'
          - '   &7trusting players, claiming etc.'
          name: '&6&lManagement Flags'
          material: skin:fcfe84ce479454d3c419d24eeeb867d418d140d9a410ed7dc2ede59cc2d35eff
          slots: 30
````