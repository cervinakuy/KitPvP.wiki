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
* [`Commands`](#KillCommands)

### Death Settings
* [`Title`](#Title)
* [`Sound`](#Sound)
* [`Commands`](#DeathCommands)
* [`Messages`](#Messages)

### Respawn Settings
* [`Commands`](#RespawnCommands)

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

### `Title`
The death title displayed when a player dies if [FancyDeath](#FancyDeath) is enabled.

* **`Title`** - The main title message
* **`Subtitle`** - The subtitle message
* **`Time`** - The respawn cooldown amount of time (in seconds)
* **`Message`** - The message displayed upon respawn

##### File Snippet
```
  Title:
    Title: '&c&lYOU DIED!'
    Subtitle: '&7You will respawn in %seconds% seconds.'
    Time: 5
    Message: '%prefix% &7Respawning...'
```

---

### `Sound`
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

### `Alias`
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

### `ClearPotionEffectsOnJoin`
Whether to clear potion effects on arena join.

---

### `ClearInventoryOnJoin`
Whether to clear inventory on arena join.

---

### `ClearInventoryOnLeave`
Whether to clear potion effects on arena leave.

---

### `ClearInventoryOnRespawn`
Whether to clear inventory on respawn in an arena.

---

### `ClearInventoryOnKit`
Whether to clear inventory upon kit selection.

---

### `ClearKitOnCommandSpawn`
Whether to clear kit after teleported to spawn using /kp spawn or /spawn (only /spawn if the [Alias](#Alias) is enabled)

---

### `PreventBlockBreaking`
Whether to prevent block breaking in an arena.\
Bypass permission: kp.arena.blockbreaking

---

### `PreventBlockPlacing`
Whether to prevent block placing in an arena.\n
Bypass permission: kp.arena.blockplacing

---

### `PreventItemDropping`
Whether to prevent item dropping in an arena.
Bypass permission: kp.arena.itemdropping

---

### `PreventHunger`
Whether to prevent hunger loss in an arena.

---

### `PreventItemDurabilityDamage`
Whether to prevent item durability damage. If enabled, all items used in an arena will be made unbreakable.

---

### `PreventChestOpen`
Whether to prevent chests from opening in an arena.

---

### `PreventFallDamage`
Whether to prevent fall damage in an arena.

---

### `PreventDeathDrops`
Whether to prevent player items from being dropped upon a player's death in an arena.

---

### `KeepWeatherAtSunny`
Whether to keep the weather at sunny in an arena.

---

### `GiveItemsOnClear`
Whether to give items (from the [Items](#Items) section, ex: kit item, leave item) on /kp clear.

---

### `GiveItemsOnRespawn`
Whether to give items (from the [Items](#Items) section, ex: kit item, leave item) on respawn in an arena.

---

### `GiveItemsOnJoin`
Whether to give items (from the [Items](#Items) section, ex: kit item, leave item) on arena join.

---

### `NoKitProtection`
If enabled, players without kits cannot hurt any other players. Players with kits are also unable to hurt players without kits. This system can be disabled entirely by disabling this option, and this option is only applicable in an arena.

---

### `FancyDeath`
Whether to put a player in spectator mode and enable a respawn cooldown after death in an arena.

---

### `ResetKillStreakOnLeave`
Whether to reset a player's kill streak after leaving an arena or server.

---

### `ToSpawnOnJoin`
Whether to teleport a player to the arena spawn upon arena join.

---

### `DeathParticles`
Whether to spawn red particles at a player's death point in an arena.
