(under construction for 2.1.6, NOT accurate to 2.1.5)

# Items Section
```
Items:
  Kits:
    Enabled: true # whether to give the kit item
    Name: '&aKit Selector &7(Right Click)' # the name of the kit item
    Material: CHEST # the material type of the kit item
    Slot: 0 # the slot the kit item will be placed into, starting a 0 (1st player slot)
    Menu: true # whether to open the built-in KitPvP menu (menu.yml)
    Commands: # typical commands section
      - 'console: All commands in this plugin have PlaceholderAPI support'
      - 'console: This command is run from the console, you can use %player%'
      - 'player: This command is run from the player, you can use %player%'
  Leave:
    Enabled: true # whether to give the leave item
    Name: '&aReturn to Hub &7(Right Click)' # the name of the leave item
    Material: WATCH # the material type of the leave item
    Slot: 8 # the slot the leave item will be placed into, starting a 0 (1st player slot)
    BungeeCord: # for bungeecord servers
      Server: Hub # must match casing EXACTLY
      Enabled: true # disable for non-bungeecord servers, see notes below
    Commands: # typical commands section
      - 'console: All commands in this plugin have PlaceholderAPI support'
      - 'console: This command is run from the console, you can use %player%'
      - 'player: This command is run from the player, you can use %player%'
```

- To use an external menu plugin, simply disable the `Menu` option under the `Kits` item, and add any command used to open the external menu
- For non-BungeeCord servers, disable the `BungeeCord` option under the `Leave` item, and use the `Commands` section to run any relevant commands to return the player to the main spawn or hub

To make other custom arena items, please see the [Creating custom arena items](https://github.com/cervinakuy/KitPvP/wiki/Creating-custom-arena-items) guide.

# Chat Section
```
Chat:
  Format: '%level% &e%player% &f%message%' # supports PlaceholderAPI placeholders
  Enabled: true # whether to use the KitPvP chat format
```

- To display rank prefixes, install PlaceholderAPI and Vault, then run `/papi ecloud download Vault`. Afterwards, simply add `%vault_prefix%` anywhere in the chat format, and it will display the prefix

# Combat Section
```
Combat:
  HitSound:
    Sound: BLAZE_HIT
    Pitch: 1
    Enabled: true
  ArrowHit:
    Message: '%prefix% &b%player% &7is on &c%health%&7.'
    Enabled: true
  ArrowReturn:
    ItemName: '&eReturnable Arrow'
    NoSpace: '%prefix% &cYou must have at least one slot open in your inventory for you to receive your arrow for your successful shot.'
    Enabled: true
```
#### HitSound
The sound played on every player hit, with customizable pitch, and toggleable.

#### ArrowHit
The message sent to a shooter when an arrow shot hits another player, informing them of their target's health, also toggleable, and requiring the permission kp.arrowmessage to display.

#### ArrowReturn
The feature to reward a successful arrow shot with another arrow to the shooter's inventory, toggleable, and requiring the permission kp.arrowreturn. NoSpace is sent when the shooter does not have an inventory slot available.

# Kill Section

```
Kill:
  SoupReward:
    NoSpace: '%prefix% &c%amount% soups could not be added to your full inventory.'
    Amount: 1
    Delay: 0
    Enabled: true
  Commands: []
```

#### SoupReward
Upon player kill, the killer receives soup as a reward. Requires permission kp.soupreturn.

`NoSpace` the message sent if the player does not have enough space for the soups in their inventory\
`Amount` amount of soups to give the player\
`Delay` delay in seconds to receive the soup after the kill\
`Enabled` whether the feature is enabled

#### Commands
Standard command section run upon a kill, but **does not** support %player%, only %killer%.

# Death Section

```
Death:
  Title:
    Title: '&c&lYOU DIED!'
    Subtitle: '&7You will respawn in %seconds% seconds.'
    Time: 5
    Message: '%prefix% &7Respawning...'
  Sound:
    Sound: AMBIENCE_THUNDER
    Pitch: 1
    Enabled: false
  Commands: []
  Messages:
    Player: '%prefix% &b%victim% &7was killed by &b%killer% &7(&c%killer_health%&7).'
    Shot: '%prefix% &b%victim% &7was shot by &b%killer% &7(&c%killer_health%&7).'
    Fall: '%prefix% &b%victim% &7fell to their doom.'
    Void: '%prefix% &b%victim% &7died from the void.'
    Fire: '%prefix% &b%victim% &7died from fire.'
    Explosion: '%prefix% &b%victim% &7blew up.'
    Unknown: '%prefix% &b%victim% &7died.'
    Enabled: true
```

- To customize the respawn cooldown, modify the `Time` option
- The commands in this section should use %victim%, not %player%

# Respawn Section

```
Respawn:
  Commands: []
```

#### Commands
Standard command section run upon player respawn, use %player% for the player name.

