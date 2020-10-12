### Documented Default levels.yml
```
Levels:
  Options:
    Experience-To-Level-Up: 100 # the amount of experience required to level up, by default 100
    Experience-Given-On-Kill: 15 # the amount of experience given to the killer after a kill
    Experience-Taken-On-Death: 5 # the amount of experience taken from the victim after a death
    Minimum-Level: 0 # the minimum level, by default 0 for new players
    Maximum-Level: 100 # the maximum level, by default 100
  Commands-On-Level-Up: # commands run on EVERY level up, supports %level% and PlaceholderAPI placeholders
    - 'player: These commands can be disabled by removing this Commands-On-Level-Up section'
  Levels:
    1:
      Prefix: '&7Level %level%'
      Commands: # commands run ONLY on leveling up to this level (level 1)
        - 'player: sample command run from player' # supports %level% and PlaceholderAPI placeholders
    2:
      Prefix: '&7Level %level%'
    3:
      Prefix: '&7Level %level%'
(...)
    Enabled: true # whether the levels system as a whole is enabled
```

### Important Notes
- If changing the maximum level, new sections **must** be added to the levels.yml with the new prefixes. For example, if the maximum level is changed to 120, 20 new sections must be added to the levels.yml. If this is not done, there **will be errors**
- None of the commands sections included in the levels.yml example above are required, and can safely be removed if unused