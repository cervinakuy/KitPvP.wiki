![In-Game Leaderboards](https://i.imgur.com/vkj0ayM.png)

### Plugin Requirements
* [HolographicDisplays](https://dev.bukkit.org/projects/holographic-displays) - to create holograms
  * or an alternative hologram plugin that supports or has a PlaceholderAPI extension
* [HolographicExtension](https://www.spigotmc.org/resources/holographicextension.18461/)
   * This plugin depends on [ProtocolLib](https://www.spigotmc.org/resources/1997/)
* [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)

### Placeholders
* **`%kitpvp_top_<identifier>_player_<rank>%`** - Gets the name of the top <rank> player in the <identifier> category
* **`%kitpvp_top_<identifier>_amount_<rank>%`** - Gets the amount of the top <rank> player in the <identifier> category

##### Valid Identifiers
* `kills`
* `deaths`
* `level`

Example usage of the placeholders can be found below.

### Setup
As an example, this will recreate the leftmost hologram depicted in the above image.

1. Run `/hd create killsLeaderboard &e&lTOP KILLS`, to create the first line
2. Add the top players:
   - Run `/hd addline killsLeaderboard &b%kitpvp_top_kills_player_1% &7- &a%kitpvp_top_kills_amount_1% kills`
   - Run `/hd addline killsLeaderboard &b%kitpvp_top_kills_player_2% &7- &a%kitpvp_top_kills_amount_2% kills`
   - Run `/hd addline killsLeaderboard &b%kitpvp_top_kills_player_3% &7- &a%kitpvp_top_kills_amount_3% kills`
   - Run `/hd addline killsLeaderboard &b%kitpvp_top_kills_player_4% &7- &a%kitpvp_top_kills_amount_4% kills`
   - Run `/hd addline killsLeaderboard &b%kitpvp_top_kills_player_5% &7- &a%kitpvp_top_kills_amount_5% kills`
   - (can be continued to add more players)

Repeat for any other desired Leaderboards.

### Additional Note
If your hologram commands are being cut off by the Minecraft command text limit, the hologram itself can be modified in `/plugins/HolographicDisplays/database.yml`, where there is no limit.