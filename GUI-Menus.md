GUI file: /plugins/PLUGINNAME/Language

# Hex Colors
You can use hex colors by inserting them in this format: `{hex}`\
Example: {#4287f5}

# Optional Item Parameters
All of our GUI menus feature full customization of the whole item language and also positions etc.\
Here are some hidden features:

* Disable items:\
Add `enabled: false` to the item.

* Set custom model data:\
Add `model-data: NUMBER` to the item.

* Set item amount\
Add `amount: NUMBER` to the item.

* Display as enchanted\
Add `enchanted: true` to the item.


# Add your own Items to a Menu
1. Add the `custom` section to the menu in your GUI file.
2. Configure the item like default items.
````
  main:
    title: '&8Main Menu'
    size: 27

    custom:
      test:
        name: '&7Name'
        lore:
        - '&7Lore'
        material: STONE
        slot: 12
        enchanted: true

    s:
      lands:
        name: '&8> &2Lands'
        lore:
        - '&7View all your lands.'
        - ' '
        - '&8- &7This includes your own'
        - '  &7lands and lands, in which'
        - '  &7you''re just a member.'
        material: GRASS
        slot: 11
````

# Conflicting Slot Ranges
If you get a warning in your console that two items have conflicting slot ranges, then you need to edit your GUI file. Find the conflicting items and edit their slots in a way that they don't overlap. Otherwise, one of the two items won't be displayed. 