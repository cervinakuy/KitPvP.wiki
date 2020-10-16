Link to the config.yml in resources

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

# PlayerTracker section

```
PlayerTracker:
  Name: '&aPlayer Tracker'
  Message: '&b&lTarget: &3%nearestplayer% &b&lDistance: &3%distance%'
  NoneOnline: '&cNo Players Online'
  TrackBelowY: 128
```
`Name` name of the player tracker item\
`Message` the message shown on the compass when tracking begins\
`NoneOnline` the message shown on the compass when no other players are found in the arena\
`TrackBelowY` for servers with high spawns, this option makes the tracker only track below a certain y-coordinate to avoid tracking players outside of the arena

# Soups Section
```
Soups:
  Name: '&aRegenerative Soups &7(Right Click)'
  RegenAmount: 6
  RemoveAfterUse: true
  Lore:
  - '&7Use this item to regain health.'
  Sound: EAT
  Pitch: 1
  Enabled: true
```
`Name` name of the soup item\
`RegenAmount` the amount of health to give when using a soup. 1 = half a heart, therefore 6 = 3 hearts\
`RemoveAfterUse` whether to remove the soup entirely from the inventory after use, or to place an empty soup (bowl)\
`Lore` lore of the soup item\
`Sound` sound played to the player when a soup is used
`Pitch` pitch of the sound
`Enabled` whether soups are enabled

# TNT Section
```
TNT:
  Name: '&aThrowable TNT &7(Right Click)'
  Enabled: true
```

# Commands Section
```
Storage:
  Type: YAML
  MySQL:
    Host: planetgallium.com
    Database: kitpvp
    Table: kitpvp_userdata
    Port: 3306
    Username: walrus
    Password: supersecretpassword
```

# Arena Section
```
Arena:
  ClearPotionEffectsOnJoin: true
  ClearInventoryOnJoin: true
  ClearInventoryOnLeave: false
  ClearInventoryOnRespawn: true
  ClearInventoryOnKit: true
  ClearKitOnCommandSpawn: true
  PreventBlockBreaking: true
  PreventBlockPlacing: true
  PreventHunger: true
  PreventItemDropping: true
  PreventItemDurabilityDamage: false
  PreventChestOpen: true
  PreventFallDamage: false
  PreventDeathDrops: true
  KeepWeatherAtSunny: true
  GiveItemsOnClear: true
  GiveItemsOnRespawn: true
  GiveItemsOnJoin: true
  NoKitProtection: true
  FancyDeath: true
  ResetKillStreakOnLeave: true
  ToSpawnOnJoin: true
  DeathParticles: true
```

#### ClearPotionEfffectsOnJoin
Whether to clear potion effects on arena join.

#### ClearInventoryOnJoin
Whether to clear inventory on arena join.

#### ClearInventoryOnRespawn
Whether to clear inventory on respawn in an arena.

#### ClearInventoryOnKit
Whether to clear inventory on kit selection.

#### ClearKitOnCommandSpawn
Whether to clear kit after teleported to spawn using /kp spawn or /spawn.

#### PreventBlockBreaking
Whether to prevent block breaking in an arena.\
Bypass permission: kp.arena.blockbreaking

#### PreventBlockPlacing
Whether to prevent block placing in an arena.\
Bypass permission: kp.arena.blockplacing

#### PreventItemDropping
whether to prevent item dropping in an arena.\
Bypass permission: kp.arena.itemdropping

#### PreventHunger
Whether to prevent hunger loss in an arena.

#### PreventItemDurabilityDamage
Whether to prevent item durability damage, or make all items unbreakable in an arena.

#### PreventChestOpen
Whether to prevent chests from opening in an arena.

#### PreventFallDamage
Whether to prevent fall damage in an arena.

#### PreventDeathDrops
Whether to prevent player items from being dropped upon a player's death in an arena.

#### KeepWeatherAtSunny
Whether to keep the weather at sunny in an arena.

#### GiveItemsOnClear
Whether to give items (from the `Items` section, ex: kit item, leave item) on /kp clear.

#### GiveItemsOnRespawn
Whether to give items (from the `Items` section, ex: kit item, leave item) on respawn in an arena.

#### GiveItemsOnJoin
Whether to give items (from the `Items` section, ex: kit item, leave item) on arena join.

#### NoKitProtection
Whether to prevent players with kits and without kits from hurting each other. Only players with kits will be able to hurt other players 
with kits. Players without kits will not be able to hurt anyone. This system can be disabled entirely by disabling this option, and this option is only applicable in an arena.

#### FancyDeath
Whether to put a player in spectator mode and enable a respawn cooldown after death in an arena.

#### ResetKillStreakOnLeave
Whether to reset a player's kill streak after leaving an arena or server.

#### ToSpawnOnJoin
Whether to teleport a player to the arena spawn upon arena join.

#### DeathParticles
Whether to spawn red particles at a player's death point in an arena.

# Spawn Section
```
Spawn:
  Time: 5
  Enabled: true
```