Welcome to the Quickitems wiki!

quickitems plugin provides 4 commands for creating items, item edition, getting item and help which lists all commands avaliable.

Command createitem creates an item with name and minecraft item id given by player and saves it to json file which should be in /quckitems folder in your plugins directory.

Syntax: /createitem <name> <id>

    name - defines item name and display name of an item. This will be used to call an item with /summonitem command

    id   - defines which minecraft basic item will be used.

Command modifyitem allows player to modify item's parameters such as its enchant, attribute, name, description, and color prefixes.

Syntax /modifyitem <name> [set/unset] <parameter-name> <parameter-property> <value>

    name  - name of an item that will be modified

    set   - choosing this option will cause to set parameter to given value
    unset - choosing this option will cause to unset given parameter

    parameter-name - group of properties of an item such as enchants, or attributes
    parameter list:
        - name: constains display name and its color prefix property
        - description: contains items description and its color prefix.
        - enchant: contains infomation about all item's enchants
        - attribute: contains information about all item's entity attributes

    parameter-properties:
        - name:
            - name: display name of an item (name that you'll se in inventory when you hover over item)
            - prefix: color code thats sets the color of item name

        - description:
            - description: description shown in inventory when you hover over item
            - prefix: color code thats sets the color of item description

        - enchant
            - any enchant that is present in vanilla minecraft. [Check them all!](https://help.minecraft.net/hc/en-us/articles/360058730912-Minecraft-List-of-Enchantments)

        - attribute
            - any attribute that is present in vanilla minecraft. [Check them all!](https://minecraft.fandom.com/wiki/Attribute#Attributes_available_on_all_living_entities)

    value - value of an property, e.g for enchant it'll be level

    e.g. command: /modifyitem titanium-pickaxe   set     enchant  minecraft:unbreaking   3
                             |    item-name   | option |parameter|       property    | value|

Command summonitem allows player to get created item into his inventory

    Syntax: /summonitem <name>

    name - item's name (that one we used while creating the item, not the display name)

Command deleteitem allows player to delete created item

    Syntax: /deleteitem <name>

    name - item's name (that one we used while creating the item, not the display name)

Command /quickitems help will show all the commands and short description of what they do.