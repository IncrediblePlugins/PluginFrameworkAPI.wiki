# Button Icons
Most buttons can have an icon.

## Icons from Resource Packs
Notice that type is set to `path` and `path` is set to the path of the texture in the resource pack. You can find a resource pack sample here: https://github.com/Mojang/bedrock-samples/releases
````
      back:
        name: '&4Back'
        type: 'path'
        path: 'textures/blocks/stone.png'
````

## Icons from URL
````
      back:
        name: '&4Back'
        path: 'https://example.com/someimage.png'
````