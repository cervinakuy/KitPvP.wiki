# Commands

### General
* **`/kp`** View information regarding KitPvP
* **`/kp help`** Displays the help message
* **`/kp reload`** Reloads the configuration
* **`/kp debug`** Debug information

### Arena
* **`/kp addspawn`** Creates a new Arena in your current world
* **`/kp delarena`** Deletes the Arena in your current world
* **`/kp spawn`** Teleports you to the spawn in your current arena
* **`/kp arena [arena]`** Teleports you to a spawn of a specific arena

### Kits
* **`/kp create [kitname]`** Creates a kit based on inventory and effects
* **`/kp delete [kitname]`** Deletes a kit
* **`/kp preview [kitname]`** Previews a kit
* **`/kp kit [kitname]`** Select your kit
* **`/kp kit [kitname] [player]`** Attempts to select a kit for another player
* **`/kp kits`** Lists all the available kits
* **`/kp clear`** Clears your current kit
* **`/kp clear [player]`** Clears the kit of another player

### Other
* **`/kp stats`** View your stats
* **`/kp stats [player]`** View the stats of another player
* **`/kp menu`** Displays the kits menu
* **`/kp setstats [player] [type] [amount]`** Change stats of a player.
* **`/kp export`** Exports all stats to the new storage format

### Aliases
* **`/spawn`** Command alias for /kp spawn (if enabled from config)
* **`/kits`** Command alias for /kp kits (if enabled from config)
* **`/kit [kitname]`** Command alias for /kp kit [kitname] (if enabled from config)
* **`/stats`** Command alias for /kp stats (if enabled from config)

### Kits
* **`/kp kit Fighter`** The Fighter Kit
* **`/kp kit Archer`** The Archer Kit
* **`/kp kit Soldier`** The Soldier Kit
* **`/kp kit Tank`** The Tank Kit
* **`/kp kit Bomber`** The Bomber Kit
* **`/kp kit Kangaroo`** The Kangaroo Kit
* **`/kp kit Warper`** The Warper Kit
* **`/kp kit Witch`** The Witch Kit
* **`/kp kit Ninja`** The Ninja Kit
* **`/kp kit Thunderbolt`** The Thunderbolt Kit
* **`/kp kit Vampire`** The Vampire Kit
* **`/kp kit Rhino`** The Rhino Kit
* **`/kp kit Trickster`** The Trickster Kit
* **`/kp kit name`** Any custom kit you create

---

# Permissions

### Gameplay
* **`kp.arena.blockbreaking`** Allows players with this permission to break blocks
* **`kp.arena.blockplacing`** Allows players with this permission to place blocks
* **`kp.arena.itemdropping`** Allows players with this permission to drop items
* **`kp.playertracker`** Allows players to use the Player Tracker
* **`kp.soupreturn`** Gives the player a soup when they kill another player
* **`kp.arrowmessage`** Displays the health of your opponent if shot is successful
* **`kp.arrowreturn`** Gives an arrow back to the shooter if shot was successful and hit a player
* **`kp.cooldownbypass`** Players with this permission bypass any kit cooldown
* **`kp.levelbypass.<level>`** Players with this permission bypass up to a certain kit level
* **`kp.xpmultiplier.<number value>`** Players with this permission receive <number value>x more XP (supports decimals too, ie 1.5)

### Commands
* **`kp.command.reload`** Give access to /kp reload
* **`kp.command.addspawn`** Gives access to /kp addspawn
* **`kp.command.delspawn`** Gives access to /kp delspawn
* **`kp.command.spawn`** Gives access to /kp spawn
* **`kp.command.clear`** Gives access to /kp clear
* **`kp.command.clear.other`** Gives access to /kp clear [player]
* **`kp.command.stats`** Gives access to /kp stats
* **`kp.command.stats.other`** Gives access to /kp stats [player]
* **`kp.command.menu`** Gives access to /kp menu
* **`kp.command.kit`** Gives access to /kp kit [kit name]
* **`kp.command.kit.other`** Gives access to /kp kit [kit name] [player]
* **`kp.command.create`** Gives access to /kp create [kit name]
* **`kp.command.delete`** Gives access to /kp delete [kit name]
* **`kp.command.kits`** Gives access to /kp kits
* **`kp.command.preview`** Gives access to /kp preview [kit name]
* **`kp.command.setstats`** Gives access to /kp setstats [player] [type] [amount]
* **`kp.command.export`** Gives access to /kp export

### Kits
* **`kp.kit.fighter`** Gives access to the Fighter Kit
* **`kp.kit.archer`** Gives access to the Archer Kit
* **`kp.kit.tank`** Gives access to the Tank Kit
* **`kp.kit.soldier`** Gives access to the Soldier Kit
* **`kp.kit.bomber`** Gives access to the Bomber Kit
* **`kp.kit.kangaroo`** Gives access to the Kangaroo Kit
* **`kp.kit.warper`** Gives access to the Warper Kit
* **`kp.kit.witch`** Gives access to the Witch Kit
* **`kp.kit.ninja`** Gives access to the Ninja Kit
* **`kp.kit.thunderbolt`** Gives access to the Thunderbolt Kit
* **`kp.kit.vampire`** Gives access to the Vampire Kit
* **`kp.kit.rhino`** Gives access to the Rhino Kit
* **`kp.kit.trickster`** Gives access to the Trickster Kit
* **`kp.kit.<custom kit name here>`** Gives access to a custom kit

### Abilities
* **`kp.ability.fighter`** Gives access to Fighter's Kit Ability
* **`kp.ability.archer`** Gives access to Archer's Kit Ability
* **`kp.ability.tank`** Gives access to Tank's Kit Ability
* **`kp.ability.soldier`** Gives access to Soldier's Kit Ability
* **`kp.ability.bomber`** Gives access to Bomber's Kit Ability
* **`kp.ability.kangaroo`** Gives access to Kangaroo's Kit Ability
* **`kp.ability.warper`** Gives access to Warper's Kit Ability
* **`kp.ability.witch`** Gives access to Witch's Kit Ability
* **`kp.ability.ninja`** Gives access to Ninja's Kit Ability
* **`kp.ability.thunderbolt`** Gives access to Thunderbolt's Kit Abililty
* **`kp.ability.rhino`** Gives access to the Rhino's Kit Ability
* **`kp.ability.vampire`** Gives access to the Vampire's Kit Ability
* **`kp.ability.trickster`** Gives access to the Trickster's Kit Ability
* **`kp.ability.<custom ability name here>`** Give access to custom kit ability
