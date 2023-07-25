To use this functionality, floodgate must be installed on the server.

# Button Icons
Most buttons can have an image.

## Icons from Resource Packs
Notice that `image` is set to the path of the texture in the resource pack. You can find a resource pack sample here: https://github.com/Mojang/bedrock-samples/releases
````
      back:
        name: '&4Back'
        image: 'textures/blocks/stone.png'
````

## Icons from URL
````
      back:
        name: '&4Back'
        image: 'https://example.com/someimage.png'
````