Signs can be created to allow for quick and easy access to aspects of KitPvP, such as selecting a kit, or changing arenas.

There are currently 6 different types of signs:
* Kit Signs
* Arena Signs
* Refill Soup Sign
* Kit Menu Sign
* Clear Kit Sign
* Stats Sign

#### Kit Signs Format
```
[kitpvp]
  kit
<kit name>
```
Please note the kit name must be _identical_ to the kit file name, and match casing as well.

#### Arena Signs Format
```
[kitpvp]
  arena
<arena name>
```
Please note the arena name must be _identical_ to the arena world name, and match casing as well.

#### Refill Soup Sign Format
```
[kitpvp]
 refill
```

#### Kit Menu Sign Format
```
[kitpvp]
  menu
```

#### Clear Kit Sign Format
```
[kitpvp]
 clear
```

#### Stats Sign Format
```
[kitpvp]
 stats
```

### Removing signs
To remove a sign, simply remove the destroy the sign and it will be unregistered. A sign can be created in that same location again if desired.