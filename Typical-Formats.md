This is under construction

### `Sound`
A typical sound section format in KitPvP configuration files.

* **`Sound`** - the specific sound itself, full list available [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html)
* **`Pitch`** - the sound pitch, allowed values ranging from -1 (deepest pitch) to 2 (highest pitch)
* **`Enabled`** - whether the sound is enabled

##### Example
```
Sound:
  Sound: AMBIENCE_THUNDER
  Pitch: 1
  Enabled: true
```