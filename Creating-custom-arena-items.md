### Adding custom arena items
Creating custom arena items (such as the kit item or leave item, items received on clear or on join) are now possible as of v2.1.1.

Here is an example of a documented custom shop item, if you want to add a shop (this would be at the top of your config.yml):
```
Items:
  Shop:
    Enabled: true # whether the item is enabled
    Name: '&aShop (&7Right Click)' # name of the item
    Item: EMERALD # material of the item
    Slot: 4 # slot of the item, the 1st slot of a player's inventory is 0
    Commands:
      Commands:
      - 'player: shop' # these are commands, this particular command runs /shop from the player
      - 'console: say %player% used the shop item' # this command runs /say from the console
      Enabled: true # whether the commands on this item are enabled
```