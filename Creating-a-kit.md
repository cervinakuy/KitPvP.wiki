### In-game creation
* To create a new kit, fill your inventory exactly as you would like it to appear when selecting the kit. The following pieces of information are saved when creating a kit:
   * Item data
      * Name
      * Lore
      * Amount
      * Enchantments
      * Durability
      * Potions (normal, splash, lingering)
      * Skulls or Heads
   * Potion effects
* When ready, type `/kp create <kitname>`, or `/kp create Test` for example

After the kit is successfully created, there will be a new .yml file with the matching kit name under `~/plugins/KitPvP/kits`. This is where you would modify anything about your kit data if you so desire.

### Kit editing
At the moment, the only recommended way to "edit" a kit to delete the kit using `/kp delete <kitname>`, and recreate it using `/kp create <kitname>`. However, you can also modify the actual kit file which is a bit more tedious. Kit files by default should be very easy to read and understand, but please note that any syntax mistakes (such as pressing tab in the file instead of using spaces) could and most likely will result in that kit breaking.

### Changing kit settings
At the top of every kit file, there is a `Kit` section. This section includes three different options which are only customizable via the kit file, and not in-game:
* `Permission` is the permission required to select the kit. By default, the permission is generated to follow the format of `kp.kit.<kitname>`, or `kp.kit.example` as an example
* `Level` is the level required to select a kit. By default, it is set to 0 so all players can access it, but can be modified if desired
* `Cooldown` is the kit cooldown. By default, it is set to 0, or no cooldown at all. If you choose to customize the cooldown of a kit, it uses four different time units:
   * `D` days
   * `H` hours
   * `M` minutes
   * `S` seconds
   * The format can be entered numerous different ways so long as time units are separated with a `:`, here are a few examples:
      * `Cooldown: 1D:12H:10M:30S`
      * `Cooldown: 10H:15S`
      * `Cooldown: 7D`
      * `Cooldown: 10S`

### Adding the kit to the kit menu
When you finish creating a kit, they are not automatically added to the menu. To do so, you need to modify the `menu.yml` file. Adding a new menu item is simple if you are careful. It is recommended you copy and paste the `Example` item at the bottom of the `menu.yml`, and simply modify it for your new kit. Make sure the indentation matches other items in the file, or else the menu will throw errors and likely not open. Here is an example for a new kit called `Knight` with comments:

```
Knight:
  Name: '&a&lKnight Kit' # the name that appears as the item name in the menu
  Item: WOOD_SWORD # the item that appears as the item in the menu
  Slot: 24 # the slot in the menu, MUST be unique
  Lore: # the text that appears under the item name in the menu
  - '&7This is the lore of the item'
  - '&7in the kit menu'
  Commands:
    Left-Click: # commands run when left clicking the item in the menu
    - 'player: kp kit Knight'
    Right-Click: # commands run when right clicking the item in the menu
    - 'player: kp preview Knight'
    Enabled: true # toggles the commands
```

It is important that you change the `Left-Click` and `Right-Click` commands include the correct kit name.