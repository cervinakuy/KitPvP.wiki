### Scope of commands
* KitPvP features customizable commands in various parts of the plugin to allow for easy integration of other plugins
* All commands in KitPvP feature PlaceholderAPI placeholder support from external plugins
* All commands in KitPvP follow the same format

### Running commands
Commands can be run from two different types of senders: `console` and `player`. Commands that are prefixed with `console` are run by the console, and commands prefixed with `player` are run by the individual player.

**Example of command section**
```
Commands:
  Commands:
  - 'console: say this command is run by console'
  - 'player: spawn'
  Enabled: true # toggles whether these commands are enabled or not
```

The above command section is enabled, and runs two commands: `/spawn` from the player, and `/say this command is run by console` from the console. There is no limit to the number of commands you can run in a specific section.

**Special notes**
* The format of commands is as follows: `'sender: command'`
  * Please note the use of single quotes (`'`), and NOT double quotes, these must be included otherwise the plugin will not be able to interpret your command
  * There must also be a space after your sender in your command, for instance: `console: say hello` NOT `console:say hello`
  * Do NOT include `/` in your command (ex: `player: /say`), otherwise your command will not run

**Sample usages**
* Commands can serve various purposes, and implement features into your KitPvP that are otherwise not provided, for instance:
  * Giving / taking money on kill / death (ex: `'console: eco give %player% 5'`)
  * Clearing a player's inventory at any time (ex: `'console: clear %player%'`)
  * etc.