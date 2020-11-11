# **UNDER CONSTRUCTION**

The main configuration for KitPvP managing many different aspects of how the plugin operates. Please be sure to read this page as thoroughly as possible before reaching out to anyone for assistance. The following sections are displayed in order of appearance.

A copy of the default config.yml can be found [here](https://github.com/cervinakuy/KitPvP/blob/master/src/main/resources/config.yml).

# Index

### Items Settings
* [`Items`](#Items)

### Chat Settings
* [`Chat`](#Chat)

### Combat Settings
* [`HitSound`](#HitSound)
* [`ArrowHit`](#ArrowHit)
* [`ArrowReturn`](#ArrowReturn)

### Kill Settings
* [`SoupReward`](#SoupReward)
* [`Commands`](#kill--commands)

### Death Settings
* [`Title`](#Title)
* [`Sound`](#Sound)
* [`Commands`](#DeathCommands)
* [`Messages`](#Messages)

### Respawn Settings
* [`Commands`](#respawn--commands)

### PlayerTracker Settings
* [`PlayerTracker`](#PlayerTracker)

### Soups Settings
* [`Soups`](#Soups)

### TNT Settings
* [`TNT`](#TNT)

### Commands Settings
* [`Alias`](#Alias)

### Storage Settings
* [`Storage`](#Storage)

### Arena Settings
* [`ClearPotionEffectsOnJoin`](#ClearPotionEffectsOnJoin)
* [`ClearInventoryOnJoin`](#ClearInventoryOnJoin)
* [`ClearInventoryOnLeave`](#ClearInventoryOnLeave)
* [`ClearInventoryOnRespawn`](#ClearInventoryOnRespawn)
* [`ClearInventoryOnKit`](#ClearInventoryOnKit)
* [`ClearKitOnCommandSpawn`](#ClearKitOnCommandSpawn)
* [`PreventBlockBreaking`](#PreventBlockBreaking)
* [`PreventBlockPlacing`](#PreventBlockPlacing)
* [`PreventItemDropping`](#PreventItemDropping)
* [`PreventHunger`](#PreventHunger)
* [`PreventItemDurabilityDamage`](#PreventItemDurabilityDamage)
* [`PreventChestOpen`](#PreventChestOpen)
* [`PreventFallDamage`](#PreventFallDamage)
* [`PreventDeathDrops`](#PreventDeathDrops)
* [`KeepWeatherAtSunny`](#KeepWeatherAtSunny)
* [`GiveItemsOnClear`](#GiveItemsOnClear)
* [`GiveItemsOnRespawn`](#GiveItemsOnRespawn)
* [`GiveItemsOnJoin`](#GiveItemsOnJoin)
* [`NoKitProtection`](#NoKitProtection)
* [`FancyDeath`](#FancyDeath)
* [`ResetKillStreakOnLeave`](#ResetKillStreakOnLeave)
* [`ToSpawnOnJoin`](#ToSpawnOnJoin)
* [`DeathParticles`](#DeathParticles)

# Descriptions

### `Chat`
Manages how the chat appears in arena worlds.

* **`Format`** - the chat format which supports PlaceholderAPI placeholders
  * `%level%` - the current level number of the player
  * `%player%` - the username of the player
  * `%message%` - the chat message
* **`Enabled`** - whether to enable this feature

##### File Snippet
```
Chat:
  Format: '%level% &e%player% &f%message%'
  Enabled: true
```

---

### `Combat` → `HitSound`
Sound played when a player hits another player.

This section follows a typical KitPvP [Sound](https://github.com/cervinakuy/KitPvP/wiki/Typical-Formats#sound) format.

##### File Snippet
```
  HitSound:
    Sound: BLAZE_HIT
    Pitch: 1
    Enabled: true
```

---

### `Combat` → `ArrowHit`
Message sent to a shooter when a player is hit with their arrow.

A shooter must have the permission **kp.arrowmessage** in order for this message to display.

* **`Message`** - message sent to the shooter
  * `%player%` - name of the shot player
  * `%health%` - health of the shot player
* **`Enabled`** - whether to enable this feature

##### File Snippet
```
  ArrowHit:
    Message: '%prefix% &b%player% &7is on &c%health%&7.'
    Enabled: true
```

---

### `Combat` → `ArrowReturn`
Gives a shooter an arrow for each successful shot.

A shooter must have the permission **kp.arrowreturn** in order to receive an arrow.

* **`ItemName`** - name of the arrow given to the player upon their successful shot
* **`NoSpace`** - message sent to a player if there is not enough space in their inventory to add an arrow
* **`Enabled`** - whether to enable this feature

##### File Snippet
```
  ArrowReturn:
    ItemName: '&eReturnable Arrow'
    NoSpace: '%prefix% &cYou must have at least one slot open in your inventory for you to receive your arrow for your successful shot.'
    Enabled: true
```

---

### `Kill` → `SoupReward`
Rewards a player with a configurable amount of soups after killing another player.

* **`NoSpace`** - message sent to a player if there is not enough space in their inventory to add a new soup
  * `%amount%` - amount of soups
* **`Amount`** - amount of soups given upon killing another player
* **`Delay`** - amount of time to delay giving the soups after a kill (in seconds)
* **`Enabled`** - whether to enable this feature

##### File Snippet
```
  SoupReward:
    NoSpace: '%prefix% &c%amount% soups could not be added to your full inventory.'
    Amount: 1
    Delay: 0
    Enabled: true
```

---

### `Kill` → `Commands`
Commands run upon kill in an arena.

This section follows a typical KitPvP [Command](https://github.com/cervinakuy/KitPvP/wiki/Typical-Formats#commands) format.

---

### `Death` → `Title`
The death title displayed when a player dies if [FancyDeath](#FancyDeath) is enabled.

* **`Title`** - main title message
* **`Subtitle`** - subtitle message
* **`Time`** - respawn cooldown amount of time (in seconds)
* **`Message`** - message displayed upon respawn

##### File Snippet
```
  Title:
    Title: '&c&lYOU DIED!'
    Subtitle: '&7You will respawn in %seconds% seconds.'
    Time: 5
    Message: '%prefix% &7Respawning...'
```

---

### `Death` → `Sound`
The sound played globally when a player dies.

This section follows a typical KitPvP [Sound](https://github.com/cervinakuy/KitPvP/wiki/Typical-Formats#sound) format.

##### File Snippet
```
  Sound:
    Sound: AMBIENCE_THUNDER
    Pitch: 1
    Enabled: false
```

---

### `Death` → `Messages`
Death messages sent in chat upon death.

* **`Enabled** - whether death messages are sent in chat at all

##### File Snippet
```
  Messages:
    Player: '%prefix% &b%victim% &7was killed by &b%killer% &7(&c%killer_health%&7).'
    Shot: '%prefix% &b%victim% &7was shot by &b%killer% &7(&c%killer_health%&7).'
    Fall: '%prefix% &b%victim% &7fell to their doom.'
    Void: '%prefix% &b%victim% &7died from the void.'
    Fire: '%prefix% &b%victim% &7died from fire.'
    Explosion: '%prefix% &b%victim% &7blew up.'
    Suicide: '%prefix% &b%victim% &7killed themselves.'
    Unknown: '%prefix% &b%victim% &7died.'
    Enabled: true
```

---

### `Respawn` → `Commands`
Commands run upon respawn in an arena.

This section follows a typical KitPvP [Command](https://github.com/cervinakuy/KitPvP/wiki/Typical-Formats#commands) format.

---

### `PlayerTracker`
This section manages all Player Tracker (compass) options.

* **`Name`** - name of the Player Tracker item
* **`Message`** - message displayed and constantly updated to the nearest player
  * `%nearestplayer%` - name of the nearest player
  * `%distance%` - distance (in blocks) of the nearest player
* **`NoneOnline`** - message displayed if there are no players with kits in the arena
* **`TrackBelowY`** - bound to only track players below this specific y-coordinate (useful for servers with high spawns)

##### File Snippet
```
  Name: '&aPlayer Tracker'
  Message: '&b&lTarget: &3%nearestplayer% &b&lDistance: &3%distance%'
  NoneOnline: '&cNo Players Online'
  TrackBelowY: 128
```

---

### `Soups`
This section manages soups within arenas.

* **`Name`** - name of the soup item. If a mushroom stew item does not have this name it will be treated like a normal mushroom stew item
* **`RegenAmount`** - amount of health given upon soup use. 1 = half a heart
* **`RemoveAfterUse`** - whether to make a soup disappear after use. If set to false, an empty bowl will be placed in place of the soup
* **`Lore`** - lore of a soup
* **`Sound`** - sound played after using a soup
* **`Pitch`** - pitch of the sound played after using a soup
* **`Enabled`** - whether to enable soups at all

##### File Snippet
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

---

### `TNT`
This section manages KitPvP's custom TNT.

* **`Name`** - name of the TNT item. If a TNT item does not have this name it will be treated like a normal block of TNT
* **`Enabled`** - whether to enable custom TNT at all 

##### File Snippet
```
TNT:
  Name: '&aThrowable TNT &7(Right Click)'
  Enabled: true
```

---

### `Commands` → `Alias`
This section manages command aliases.

* **`Spawn`** - whether to allow /spawn to redirect to /kp spawn
* **`Kit`** - whether to allow /kit <kit name> to redirect to /kp kit <kit name>
* **`Kits`** - whether to allow /kits to redirect to /kp kits
* **`Stats`** - whether to allow /stats to redirect to /kp stats

##### File Snippet
```
Commands:
  Alias:
    Spawn: false
    Kit: false
    Kits: false
    Stats: false
```

---

### `Arena` → `ClearPotionEffectsOnJoin`
Whether to clear potion effects on arena join.


##### File Snippet
```
  ClearPotionEffectsOnJoin: true
```

---

### `Arena` → `ClearInventoryOnJoin`
Whether to clear inventory on arena join.

##### File Snippet
```
  ClearInventoryOnJoin: true
```

---

### `Arena` → `ClearInventoryOnLeave`
Whether to clear potion effects on arena leave.

##### File Snippet
```
  ClearInventoryOnLeave: false
```

---

### `Arena` → `ClearInventoryOnRespawn`
Whether to clear inventory on respawn in an arena.

##### File Snippet
```
  ClearInventoryOnRespawn: true
```

---

### `Arena` → `ClearInventoryOnKit`
Whether to clear inventory upon kit selection.

##### File Snippet
```
  ClearInventoryOnKit: true
```

---

### `Arena` → `ClearKitOnCommandSpawn`
Whether to clear kit after teleported to spawn using /kp spawn or /spawn (only /spawn if the [Alias](#Alias) is enabled)

##### File Snippet
```
  ClearKitOnCommandSpawn: true
```

---

### `Arena` → `PreventBlockBreaking`
Whether to prevent block breaking in an arena.\
Bypass permission: **kp.arena.blockbreaking**

##### File Snippet
```
  PreventBlockBreaking: true
```

---

### `Arena` → `PreventBlockPlacing`
Whether to prevent block placing in an arena.\n
Bypass permission: **kp.arena.blockplacing**

##### File Snippet
```
  PreventBlockPlacing: true
```

---

### `Arena` → `PreventItemDropping`
Whether to prevent item dropping in an arena.
Bypass permission: **kp.arena.itemdropping**

##### File Snippet
```
  PreventItemDropping: true
```

---

### `Arena` → `PreventHunger`
Whether to prevent hunger loss in an arena.

##### File Snippet
```
  PreventHunger: true
```

---

### `Arena` → `PreventItemDurabilityDamage`
Whether to prevent item durability damage. If enabled, all items used in an arena will be made unbreakable.

##### File Snippet
```
  PreventItemDurabilityDamage: false
```

---

### `Arena` → `PreventChestOpen`
Whether to prevent chests from opening in an arena.

##### File Snippet
```
  PreventChestOpen: true
```

---

### `Arena` → `PreventFallDamage`
Whether to prevent fall damage in an arena.

##### File Snippet
```
  PreventFallDamage: false
```

---

### `Arena` → `PreventDeathDrops`
Whether to prevent player items from being dropped upon a player's death in an arena.

##### File Snippet
```
  PreventDeathDrops: true
```

---

### `Arena` → `KeepWeatherAtSunny`
Whether to keep the weather at sunny in an arena.

##### File Snippet
```
  KeepWeatherAtSunny: true
```

---

### `Arena` → `GiveItemsOnClear`
Whether to give items (from the [Items](#Items) section, ex: kit item, leave item) on /kp clear.

##### File Snippet
```
  GiveItemsOnClear: true
```

---

### `Arena` → `GiveItemsOnRespawn`
Whether to give items (from the [Items](#Items) section, ex: kit item, leave item) on respawn in an arena.

##### File Snippet
```
  GiveItemsOnRespawn: true
```

---

### `Arena` → `GiveItemsOnJoin`
Whether to give items (from the [Items](#Items) section, ex: kit item, leave item) on arena join.

##### File Snippet
```
  GiveItemsOnJoin: true
```

---

### `Arena` → `NoKitProtection`
If enabled, players without kits cannot hurt any other players. Players with kits are also unable to hurt players without kits. This system can be disabled entirely by disabling this option, and this option is only applicable in an arena.

##### File Snippet
```
  NoKitProtection: true
```

---

### `Arena` → `FancyDeath`
Whether to put a player in spectator mode and enable a respawn cooldown after death in an arena.

##### File Snippet
```
  FancyDeath: true
```

---

### `Arena` → `ResetKillStreakOnLeave`
Whether to reset a player's kill streak after leaving an arena or server.

##### File Snippet
```
  ResetKillStreakOnLeave: true
```

---

### `Arena` → `ToSpawnOnJoin`
Whether to teleport a player to the arena spawn upon arena join.

##### File Snippet
```
  ToSpawnOnJoin: true
```

---

### `Arena` → `DeathParticles`
Whether to spawn red particles at a player's death point in an arena.

##### File Snippet
```
  DeathParticles: true
```
