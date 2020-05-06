### View-Permission
Sample usage:
```
  Example:
      Name: '&a&lItem'
      Item: WOOD_SWORD
      Slot: 0
      View-Permission: kp.kit.example # this is the option
      Lore:
      - '&7Lore of this item'
      Commands:
        Left-Click:
        - 'player: kp kit Example'
        Right-Click:
        - 'player: kp preview Example'
        Enabled: true
```

`View-Permission` is an _optional_ setting which can be added to an item in the menu.yml to hide an item if a player does not have the specified permission. Please note in order for this feature to work, you must enable `Hide-Items-With-No-Permission` at the top of the menu.yml. In the above example, the `Example` will not show at all if the player does not have the permission `kp.kit.example`.