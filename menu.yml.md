KitPvP by default has a built-in menu feature to easily access and select kits.

# Index

### General Settings
* [`Title`](#general--title)
* [`Size`](#general--size)

### Items Section
* [`Items`](#items)

# Descriptions

### `General` → `Title`
Title of the kit menu. Supports color codes.

##### File Snippet
```
    Title: 'Kits'
```

---

### `General` → `Size`
Size of the kit menu. Valid values: 9, 18, 27, 36, 45, 54. Each one adds a new GUI line.

##### File Snippet
```
    Size: 54
```

---

### `Items`
This section holds all the individual menu item sections.

* **`<slot number>`** - the section header is the menu slot number, with 0 being the first slot
  * **`Name`** - name displayed in the menu
  * **`Material`** - material of the menu item
  * **`Lore`** - lore of the menu item
  * **`Commands`** - commands section
    * **`Left-Click`** - commands executed upon left click on this menu item, commands follow typical [Commands](https://github.com/cervinakuy/KitPvP/wiki/Typical-Formats#commands) format
    * **`Right-Click`** - commands executed upon right click on this menu item, commands follow typical [Commands](https://github.com/cervinakuy/KitPvP/wiki/Typical-Formats#commands) format

##### Sample Menu Item
```
    25:
      Name: '&a&lExample Kit'
      Material: WOOD_SWORD
      Lore:
      - '&7This is the example of a custom'
      - '&7kit you can create using KitPvP.'
      - '&7You can make a custom kit using your'
      - '&7own inventory, potion effects, and enchantments'
      - '&7using /kp create kitName. Make sure to add it to'
      - '&7the menu.yml!'
      Commands:
        Left-Click:
        - 'player: kp kit Example'
        Right-Click:
        - 'player: kp preview Example'
```
